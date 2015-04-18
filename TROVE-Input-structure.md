Introduction
The Hamiltonian operator consists of two parts:

$$
H = H_{\rm vib} + \frac{1}{2} \sum_{\alpha \beta} J_{\alpha} G_{\alpha\beta} J_{\beta} + \frac{1}{2} \sum_{\alpha \lambda} (p_\lambda G_{\lambda\alpha} + G_{\lambda\alpha} p_\lambda ) J_{\alpha} 
$$

---

# Header


i) the pure vibrational part (
$J=0$
)
$$
H = \frac{1}{2} \sum_{\lambda \mu} p_\lambda G_{\lambda\mu} p_\mu  + V + U
$$
2) and the rotational part (last two terms in
$H$
). 
In the latter
$ G_{\alpha\beta}$
and
$ p_\lambda$
are pure vibrational objects, i.e. functions of the internal vibrational coordinates
$q_\lambda$
whilst
$J_{\alpha}$
are the rotational angular momentum operators. Here
$\alpha = x,y,z$
, and
$i = 1\ldots N$
,
$N$
is the number of vibrational degrees of freedom.
Step 1. Computation of the matrix elements of Hamiltonian on the vibrational (J=0) contracted basis set (h2o_dvr_saveall_p32.inp).
During this step
a) the expansion of the kinetic energy term
$ G_{\alpha\beta}$
, the potential function V, and (if required external save) of the electric dipole moment function
$\mu_{\alpha}$
in terms of the internal coordinates
$q_\lambda$
are generated and stored (if required hamiltonian save or kinetic save or potential save) on the disk;
b) 1D primitive basis functions
$\phi_n(q_n)$
and all 1D matrix elements necessary for the later use are generated and stored (if required hamiltonian save or basis_set save);
c) two reduced Schödinger equations for stretching and bending are solved independently (classes 1,2) in order to generated two contracted basis sets; the obtained contracted basis functions
$\Phi_N^{\Gamma,{\rm str}}$
and
$\Phi_N^{\Gamma,{\rm bend}}$
are classified in terms of the C3v symmetry group (); the obtained contracted eigenfunctions and eigenvalues are stored on disk (if required contract save);
d) the new contracted basis functions are formed as products of the two basis representations,
$\Phi_N^{\Gamma,{\rm str}}$
and
$\Phi_N^{\Gamma,{\rm bend}}$
and then symmetrized to form the vibrational contracted basis functions
$\Phi_{NM}^{\Gamma}$
; 
e) the vibrational matrix elements of the vibrational part of the Hamiltonian operator Hvib are computed; 
f) vibrational matrix elements of the ro-vibrational part of the Kinetic energy operator (i.e. G and pG+Gp) are computed and stored on disk (if required matelem save); 
g) the matrix elements of the dipole moment function  (as an external function) are computed and stored (if required extmatelem save);
h) the Hamiltonian matrix is diagonalized for J=0; the obtained eigenfunctions and eigenvalues are stored (if required eigenfunc save).
All files for storing are called checkpoints and have extensions *.chk. Here is the list of such files ordered correspondingly:
hamiltonian.chk (hamiltonian save, which is also a combination of key words potential+kinetic+basis_set. The latter can be called independently); the expansion constants of the external functions (like dipole) are also stored in hamiltonian.chk if required
numerov_bset.chk, prim_bset.chk hamiltonian save or basis_set save;
contr_vectors.chk, contr_descr.chk, contr_quanta.chk contract save;
and f) contr_matelem.chk matelem save.
contr_external.chk extmatelem save.
eigen_vectors0.chk, eigen_descr0.chk, eigen_quanta0.chk eigenfunc save.
The checkpointed data can be withdrawn by changing the corresponding keyword save to read. The key none switches the corresponding checkpointing off. Alternatively one can simply remove the line with unnecessary checkpoint. The data in checkpoints are stored in the unformatted way mostly. The only exceptions with text format (ASCII), which might be useful to look into, are eigen_descr0.chk and contr_descr.chk. At the top of these files there is a so-called "fingerprint" of the current job. TROVE will use this fingerprint to check whether proper checkpoints are select for the calculations. This is to prevent possible mixing-ups of wrong checkpoints from different projects. Besides, eigen_descr0.chk contains all J=0 eigenvalues written with 12 digits after the decimal point. The same eigenvalues also appear in the standard output (only with four digits after the decimal point). Generally, however, there is no a big necessity to open the checkpoint files. They are more for the program than for a
user.
The checkpoint directive for the Step 1 can look as follows 
(not case or position sensitive), see h2o_dvr_saveall_p32.inp
CHECK_POINT  (save,read,none,join,divide)
HAMILTONIAN  save
external     save (if dipole is provided)
CONTRACT     save
matelem      save
extmatelem   save (if dipole is provided)
eigenfunc    save
END
Parentheses are used for comments and not seen by the program.
Only when the checkpoint file contr_matelem.chk is created one can do the J>0 calculations using the same executable but slightly different input file. Towards this end the following changes from 'save' to 'read' in the CHECK_POINT section are required (except maybe for EIGENFUNC):
CHECK_POINT
 hamiltonian read
 eigenfunc   none
 contract    read
 matelem     read 
END
Here eigenfunc should be set to none if the eigenfunctions are not needed to be saved on the disk.
Besides change Jrot 0 in the BASIS section to the J value required, e.g.
BASIS
  0,'JKtau', Jrot 1
  1,'numerov','linear', 'morse',  range 0, 8, resc 2.0, points 1000, borders -0.4,1.0
  1,'numerov','linear', 'morse',  range 0, 8, resc 2.0, points 1000, borders -0.4,1.0
  2,'numerov','linear', 'linear', range 0,16, resc 1.0, points 2000, borders  -0.9,1.4
END
(see h2o_dvr_j1.inp)
It is recommended to add a keyword ZPE to the section DIAGONALIZER in order to get the calculated term values in the output relative to the zero point energy:
DIAGONALIZER
 syev      
 nroots  4000 
 gamma 1 2 3 4
 ZPE  4635.918363747097
end
The zero point energy (ZPE) value can be taken either from the output files for J=0 (search for Zero-point-energy) or from eigen_descr0.chk (the very first energy in the list).
J=0 representation
It is more efficient however to do the for J>0 calculations in the following J=0 representation, which is generated as follows (h2o_dvr_j0mat.inp):
In this representation the puer vibrational part of the Hamiltonian is diagonal
and the Hamiltonian matrix takes the following form
Step 2. The obtained J=0 eigenfunctions will be used as a basis set for J>0. Towards this end matrix elements of the Hamiltonian on these J=0 eigenfunctions are generated.
in the input file anywhere in the section CONTRACTION set (without brackets)
model vibrational or
model J=0
or add a line 
vibrational (old version)
in the section CHECK_POINT add the new line(s) (any place)
j0_matelem save and (if required) j0_external save. The latter is needed to convert the dipole moment matrix elements into the J=0 representation as well, while the former will do this for the Hamiltonian matrix.
and finally set contract save
Now this section is given by
CHECK_POINT 
hamiltonian  read 
eigenfunc    none 
contract     save 
matelem      none
j0_matelem   save
j0_external  save  (if dipole moment is given)
END
When this input is run with TROVE as an outcome (apart form
the standard output) a new checkpoint file j0_matelem.chk (and j0_extmatelem.chk if required) is created, in which all necessary vibrational matrix elements of the Hamiltonian in the J=0 representation are stored. The advantages of the J=0 representation is that the final basis set size for J>0 can be reduced without loosing in the accuracy too much.
Now the J>0 eigenvalues and eigenvectors can be computed as follows.
Step 3. Calculations of ro-vibrational (J≥0) energies and eigenvectors utilizing the J=0 representation (h2o_dvr_j0mat_j1.inp).
1. The CHECK_POINT section takes the following form
CHECK_POINT
hamiltonian read
eigenfunc   none
contract    read
matelem     read
external    none
END
All lines above with none can be removed:
CHECK_POINT
hamiltonian read
contract    read
matelem     read
END
2. Change 0,'JKtau', Jrot 0 to the required J-value in BASIS
See, for example, for J=1 
(h2o_dvr_j0mat_j1.inp)
3. In the latter example the DIAGONALIZATION section takes the form

`DIAGONALIZER
 syev      
 nroots  4000 
 gamma 1 2 3 4
 ZPE  4635.918363747097
end`


or

`DIAGONALIZER`

 `syev      `
 `nroots  4000 `
 `gamma 1 2 `
 `ZPE  4635.918363747097`
 `slow  (optional)`
`end`

The line
nroots   4000 1000    (number of roots)
nroots   4000 4000  4000 4000   (number of roots)
defines how many (lowest) eigenvalues must be computed for each symmetry (A1 A2 B1 B2). There is a shorter version of the nroots directive:
nroots  200
which will tell the program to compute 200 eigenvalues for each symmetries. The key gamma defines the symmetries to be processed. For example gamma 2 3 is for A2 B1 symmetries only. 
The directive enermax 20000.0 is to an alternative to nroots, which tells the program to computed all energies below this value (cm-1).
The last (optional) line with slow is responsible for the pre-diagonalization stage, i.e. when the Hamiltonian matrix is being formed. The slow command will tell the program to switch to the regime with less memory (with factor of about 1.5 - 2) but longer computational time (~1.5 times). This turns to be rather helpful for high J especially in cluster machines.
The energies in the output file are listed at the end and can be found by searching for (e.g.) “irreducible” or even “irred”, which is a part of the line “Variational solution - irreducible representation” appearing before each symmetry block.
Intensities (using PH3 as an example)
For the intensities the eigenvectors are need to be generated during Step3. along with the eigenvalue , i.e. they have to be ‘checkpoint-ed’ by switching to eigenfunc savein the CHECK_POINT section (see ph3_dms_j0eigen_j2_03.inp).
Step. 4. Transition moments (ph3_tm_01_04.inp)
Providing that the eigenfunctions have been stored either in the standard contracted (eigen_vectors0.chk, eigen_descr0.chk, eigen_quanta0.chk) or in the J=0 (J0eigen_vectors0.chk, J0eigen_descr0.chk, J0eigen_quanta0.chk) representation, the transition moments can be invoked by including in the input (anywhere after ZMAT) the following section:
INTENSITY
  tm
THRESH_TM  1e-12
ZPE   5215.600513482816
  selection (rules) 1 1 1
  J,  0,0
  v 1, lower 0, 30, upper 0, 30
  v 2, lower 0, 30, upper 0, 30
  v 3, lower 0, 30, upper 0, 30
  v 4, lower 0, 30, upper 0, 30
  v 5, lower 0, 30, upper 0, 30
  v 6, lower 0, 61, upper 0, 60
  freq-window  -0.001,  12000.0
  energy low   -0.001, 4000.00, upper   -0.00,  8000.0
END
The transition moments between states i and f
will be calculated as well as the matrix elements of the individual dipole moment components , subject to the filters given in the INTENSITY section (last 9 lines).
Step. 5. Line list: Absorption intensities (cm/mol), line strength (D) and Einstein coefficients (1/s) (see ph3_intensity_J02_04.inp), example for J=0,1.
Providing that all required eigenfunctions have been computed and stored (e.g. J0eigen_vectors0.chk, J0eigen_descr.chk, J0eigen_quanta0.chk and J0eigen_vectors1.chk, J0eigen_descr1.chk, J0eigen_quanta1.chk), the line list production can be invoked as follows
INTENSITY
  absorption
  THRESH_INTES  1e-12
  THRESH_LINE   1e-12
  THRESH_COEFF  1e-18
  TEMPERATURE   300.0
  Partition     1000.0
  GNS           8.0  8.0  8.0
  ZPE   5215.600513482816
  selection (rules) 1 1 2
  J,  0,2
  v 1, lower 0, 30, upper 0, 30
  v 2, lower 0, 30, upper 0, 30
  v 3, lower 0, 30, upper 0, 30
  v 4, lower 0, 30, upper 0, 30
  v 5, lower 0, 30, upper 0, 30
  v 6, lower 0, 61, upper 0, 60
  freq-window  -0.001,  12000.0
  energy low   -0.001, 4000.00, upper   -0.00,  8000.0
END
Here is a more advanced version of the intensity section with an option to swap some (or all) eigenvectors to the disk instead of keeping them in RAM (see ph3_intensity_J02_04.inp):
INTENSITY
  absorption
  THRESH_INTES  1e-12
  THRESH_LINE   1e-12
  THRESH_COEFF  1e-18
  TEMPERATURE   300.0
  Partition     1000.0
  GNS           8.0  8.0  8.0
  ZPE   5215.600513482816
  selection (rules) 1 1 2
  swap_size  10000  (number of eigenvectors to be kept in RAM)
  swap  none   (none,read,save)
  factor 0.9
  increment  100000 (optional: find energy range for a given number of lines)
  J,  0,2
  v 1, lower 0, 30, upper 0, 30
  v 2, lower 0, 30, upper 0, 30
  v 3, lower 0, 30, upper 0, 30
  v 4, lower 0, 30, upper 0, 30
  v 5, lower 0, 30, upper 0, 30
  v 6, lower 0, 61, upper 0, 60
  freq-window  -0.001,  12000.0
  energy low   -0.001, 4000.00, upper   -0.00,  8000.0
END
Here factor and THRESH_COEFF are used to compress the eigenvectors by this factor, which helps (info) to free memory and thus to keep more eigenvectors in RAM. factor depends on the used in combination, and (ii) to speed the calculations of the intensities.
Checkpoint files:
Standard (contracted) representation
contr_vectors.chk contracted basis functions. 
contr_descr.chk aux-file with the description of the contracted basis functions.
contr_quanta.chk aux-file with the energies corresponding to the contracted basis functions.
hamiltonian.chk expansion coefficients of the Hamiltonian, (optionally) of the external function (e.g. DMS, if required), and the matrix element in terms of the primitive basis set. Always computed on the very first run and used in all other calculations by switching on the checkpoint hamiltonian read. 
numerov_bset.chk contains the Numerov-basis functions (direct access). 
prim_bset.chk contains the description of the primitive basis set.
eigen_vectors$J$.chk eigenvectors in the unformatted (direct) form for J=$J$.
eigen_descr$J$.chk aux-file containing the description of eigenvectors in formatted form for J=$J$.
eigen_quanta$J$.chk eigenvalues (cm-1) and quantum numbers for J=$J$.
contr_extfield.chk vibrational matrix elements of the external function (e.g. DMS) in the representation of contracted basis functions. Required (for example) for the intensity or transition moments calculations.
contr_matelem.chk vibrational matrix elements of the Hamiltonian in the representation of contracted basis functions. Necessary for all J>0 calculations.
J=0 basis set representation
J0contr_vectors.chk   	J=0 contracted basis functions.  
J0contr_descr.chk     	aux-file with the description of the J=0  contracted basis functions.
J0contr_quanta.chk    	aux-file with the energies  corresponding to the J=0 contracted basis functions.
J0eigen_vectors$J$.chk eigenvectors in the unformatted (direct) form for J=$J$.
J0eigen_descr$J$.chk aux-file containing the description of eigenvectors in formatted form for J=$J$.
J0eigen_quanta$J$.chk eigenvalues (cm-1) and quantum numbers for J=$J$.
J0_extfield.chk vibrational matrix elements of the external function (e.g. DMS) in in the J=0 basis set representation. Required (for example) for the intensity or transition moments calculations. 
J0_matelem.chk vibrational matrix elements of the Hamiltonian in the J=0 basis set representation. Necessary for all J>0 calculations.