Coming from David C. Lay's _Linear Algebra and Its Applications_ to Sheldon Axler's _Linear Algebra Done Right_ (LADR) is a major shift in perspective. Lay is matrix-first, computational, and application-oriented, while Axler is **operator-first, coordinate-free, and proof-based** (famously avoiding determinants until the very end).

  

Since you already have the matrix intuition from Lay, you don't need to re-learn what a vector space or eigenvalue "feels" like. Instead, focus on **how Axler rebuilds the subject without relying on matrices or coordinates**, and pay close attention to his foundational definitions—which differ subtly from Lay's.

### 1. What to Focus On in LADR

#### A. Definitional & Notational Differences from Lay (Chapters 1–3)

- **Lists vs. Sets:** Lay defines linear independence and bases using _sets_ of vectors. Axler deliberately uses **ordered lists** $(v_1, \dots, v_n)$ so repeated vectors are automatically linearly dependent and ordering matters when associating matrices later.
    
- **Complex Vector Spaces ($\mathbb{F} = \mathbb{R}$ or $\mathbb{C}$):** Lay works almost exclusively over $\mathbb{R}^n$ and only brings in $\mathbb{C}$ briefly for complex eigenvalues. Axler treats $\mathbb{R}$ and $\mathbb{C}$ on equal footing from page 1—pay attention to where proofs fail over $\mathbb{R}$ and require $\mathbb{C}$ (e.g., existence of eigenvalues, Jordan/Schur forms).
    
- **Subspace Sums & Direct Sums (Section 1C):** Lay barely touches direct sums early on. In LADR, $U_1 \oplus \dots \oplus U_m$ is the central structural tool used everywhere instead of block matrices.
    
- **Linear Maps Before Matrices (Chapter 3):** In Lay, a linear transformation _is_ basically matrix multiplication $x \mapsto Ax$. In Axler, a linear map $T \in \mathcal{L}(V, W)$ is an abstract coordinate-free object, and its matrix $\mathcal{M}(T)$ is only a representation after choosing bases. Focus heavily on **Section 3D (Invertibility and Isomorphisms)** and **Section 3F (Duality)**—duality is barely in Lay, so read 3F carefully.
    

#### B. The Core of LADR: Eigenvalues & Operator Structure (Chapters 5 & 8)

- **Existence of Eigenvalues Without Determinants (Section 5A):** Lay finds eigenvalues by solving $\det(A - \lambda I) = 0$. Axler proves every operator on a finite-dimensional complex vector space has an eigenvalue using the list $(v, Tv, T^2v, \dots, T^nv)$ and factoring a polynomial over $\mathbb{C}$. Master this proof—it is the signature move of the entire book.
    
- **Upper-Triangular Matrices & Schur's Theorem (Sections 5C & 6B):** Lay emphasizes diagonalization and Jordan normal form. Axler emphasizes **upper-triangularization** (every operator over $\mathbb{C}$ has an upper-triangular matrix in some basis, and an _orthonormal_ basis by Schur's theorem).
    
- **Generalized Eigenspaces & Nilpotent Operators (Chapter 8):** Lay introduces generalized eigenvectors computationally to find Jordan chains. Axler builds the full structural decomposition $V = G(\lambda_1, T) \oplus \dots \oplus G(\lambda_m, T)$ via $\operatorname{null}(T - \lambda I)^{\dim V}$ and nilpotent operators.
    

#### C. Inner Product Spaces & Spectral Theorems (Chapters 6 & 7)

- **Adjoints Without Conjugating Matrices First (Section 7A):** Lay defines the transpose/conjugate transpose directly on matrices. Axler defines the adjoint $T^*$ abstractly via $\langle Tv, w \rangle = \langle v, T^*w \rangle$, and only _then_ proves its matrix is the conjugate transpose.
    
- **The Complex vs. Real Spectral Theorems (Section 7B):** Lay proves the symmetric spectral theorem ($A = PDP^T$) using determinant-based eigenvalues. Axler proves the **Complex Spectral Theorem** (normal operators $\iff$ orthonormal eigenbasis) first using Schur's theorem, and deduces the **Real Spectral Theorem** (self-adjoint operators) from it.
    
- **Singular Value Decomposition (Section 7C / 7D):** Compare Axler's operator-level proof of SVD (using $\sqrt{T^*T}$ and polar decomposition) with Lay's $A^TA$ matrix computation.
    

### 2. Practical Study Advice

1. **Resist the urge to immediately pick a basis and turn $T$ into a matrix:** Because you read Lay, your first instinct when proving something about an operator $T$ will be _"let $(v_1, \dots, v_n)$ be a basis, write the matrix $A$, and compute."_ Force yourself to prove statements using **subspaces, $\operatorname{null} T$, $\operatorname{range} T$, invariant subspaces, and direct sums** first. Only introduce a basis when the theorem explicitly asks for one.
    
2. **Translate Lay's matrix facts into Axler's operator language as you go:** Whenever you encounter a theorem in LADR (like $\dim V = \dim \operatorname{null} T + \dim \operatorname{range} T$, or $T$ is diagonalizable $\iff V = E(\lambda_1, T) \oplus \dots \oplus E(\lambda_m, T)$), mentally match it to the matrix version you already know from Lay (Rank-Nullity for matrices, $A = PDP^{-1}$). Your Lay background gives you strong intuition for _whether_ a statement is true—use LADR to learn _why_ it is true without coordinates.
    
3. **Do the proofs in the exercises—especially the "false unless..." ones:** In Lay, exercises are largely computational with a few "True/False" questions. In Axler, the exercises _are_ the course. Pay special attention to exercises asking for counterexamples over $\mathbb{R}$ vs. $\mathbb{C}$ or infinite-dimensional spaces (like $\mathcal{P}(\mathbb{F})$ or $\mathbb{F}^\infty$), as these expose the exact hypotheses needed in every theorem.
    
4. **Don't skip Chapter 4 (Polynomials):** Lay assumes polynomial facts implicitly. Chapter 4 of LADR is very short, and Axler uses the Division Algorithm for polynomials and the Fundamental Theorem of Algebra directly to prove the existence of eigenvalues in Chapter 5.