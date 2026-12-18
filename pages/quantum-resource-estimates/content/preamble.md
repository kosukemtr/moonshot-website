# 量子リソース見積もりメモ

作成日: 2026-06-16  
対象: 量子コンピューターによる素因数分解、離散対数、ECDLP、Grover型探索、量子化学、量子シミュレーション  
方針: 表中の数値は、保存済みPDF本文に明記された値だけを記載する。単位表記は読みやすさのために統一する。PDFリンクは該当値が載っているページへ飛ぶ `#page=` 付きリンクにする。

## 表記・単位

- `q`: physical qubits または logical qubits の個数。どちらかは列名で区別する。
- `kq`: kiloqubits。`1 kq = 1,000 q`。
- `Mq`: megaqubits。`1 Mq = 1,000,000 q`。
- `Bq`: billion qubits。`1 Bq = 1,000,000,000 q`。
- `megaqubitdays`: 時空間体積の単位。`1 megaqubitday = 1,000,000 physical qubits × 1 day`。
- `NL`: Xue and Covey 2026 の表記で、Table IIでは各QPUモジュール内のsurface-code logical qubits数を表す。これはmemoryを除くper-module値であり、アルゴリズム全体の総論理量子ビット数ではない。
- `QEC cycle`: エラー訂正サイクル。論文により `surface code cycle`、`code cycle`、`stabilizer measurement cycle`、`measurement time` として扱われる。
- `code distance (d)`: 量子誤り訂正コードの距離。回路深さやcode cycle数ではないので、主表では専用列に分ける。
- `reaction time`: 測定結果に応じた古典制御の反応時間。
- `shot`: 確率的アルゴリズムの1回の実行・試行。1 shotで成功するとは限らない場合、論文は期待shot数、retry risk、per-shot runtimeなどを別々に報告することがある。
- `論理ゲート数`: 表中の `Toffoli`、`T gates`、`CNOT`、`X` などのゲート数は、特に断りがない限り論理回路上のゲート数として読む。`surface code cycles`、`QEC cycles`、`CCZ states`、magic state数は論理ゲート数そのものではないので、行内で区別する。
- `quantum security parameter (qs)`: Gheorghiu and Mosca 2019では、security parameterを「破るのに必要なfundamental operations数のlog2」と定義している。この論文の対称鍵・ハッシュの解析ではfundamental operationsをsurface code cyclesとして扱う（[定義箇所](https://arxiv.org/pdf/1902.02332#page=3), [Table I](https://arxiv.org/pdf/1902.02332#page=18)）。

## 保存済みPDF

- [Gidney and Ekera, 2021, How to factor 2048 bit RSA integers in 8 hours using 20 million noisy qubits](https://arxiv.org/pdf/1905.09749)
- [Gidney, 2025, How to factor 2048 bit RSA integers with less than a million noisy qubits](https://arxiv.org/pdf/2505.15917)
- [Webster et al., 2026, The Pinnacle Architecture: Reducing the cost of breaking RSA-2048 to 100 000 physical qubits using quantum LDPC codes](https://arxiv.org/pdf/2602.11457)
- [Cain et al., 2026, Shor's algorithm is possible with as few as 10,000 reconfigurable atomic qubits](https://arxiv.org/pdf/2603.28627)
- [Xue and Covey, 2026, Factoring 2048 bit RSA integers with a half-million-qubit modular atomic processor](https://arxiv.org/pdf/2605.03951)
- [Babbush et al., 2026, Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations](https://arxiv.org/pdf/2603.28846)
- [Schrottenloher, 2026, Optimized Point Addition Circuits for Elliptic Curve Discrete Logarithms](https://arxiv.org/pdf/2606.02235)
- [Gheorghiu and Mosca, 2019, Benchmarking the quantum cryptanalysis of symmetric, public-key and hash-based cryptographic schemes](https://arxiv.org/pdf/1902.02332)
- [Chevignard, Fouque, Schrottenloher, 2025, Reducing the Number of Qubits in Quantum Factoring](https://eprint.iacr.org/2024/222.pdf)
- [Fowler et al., 2012, Surface codes: Towards practical large-scale quantum computation](https://arxiv.org/pdf/1208.0928)
- [Gidney, 2017, Factoring with n + 2 clean qubits and n - 1 dirty qubits](https://arxiv.org/pdf/1706.07884)
- [Ekera and Hastad, 2017, Quantum algorithms for computing short discrete logarithms and factoring RSA integers](https://arxiv.org/pdf/1702.00249)
- [Regev, 2024, An Efficient Quantum Factoring Algorithm](https://arxiv.org/pdf/2308.06572)
- [QREChem, 2024, Quantum Resource Estimation Software for Chemistry](https://arxiv.org/pdf/2404.16351)
- [Yoshioka et al., 2022/2024, Hunting for quantum-classical crossover in condensed matter problems](https://arxiv.org/pdf/2210.14109)
- [Lee et al., 2020, Even more efficient quantum computations of chemistry through tensor hypercontraction](https://arxiv.org/pdf/2011.03494)
- [von Burg et al., 2020, Quantum computing enhanced computational catalysis](https://arxiv.org/pdf/2007.14460)
- [Reiher et al., 2016, Elucidating Reaction Mechanisms on Quantum Computers](https://arxiv.org/pdf/1605.03590)
- [Goings et al., 2022, Reliably assessing the electronic structure of cytochrome P450 on today's classical computers and tomorrow's quantum computers](https://arxiv.org/pdf/2202.01244)
- [Rocca et al., 2024, Reducing the runtime of fault-tolerant quantum simulations in chemistry through symmetry-compressed double factorization](https://arxiv.org/pdf/2403.03502)
- [Beverland et al., 2022, Assessing requirements to scale to practical quantum advantage](https://arxiv.org/pdf/2211.07629)
- [Zink and Vignoli, 2026, Hardware-Aware Scheduling and Resource Estimates with qLDPC Codes on Neutral-Atom Arrays](https://arxiv.org/pdf/2612.07454v1)
- [Suresh, 2026, Mesh-Independent Preconditioning of Quantum Linear Solvers for the Periodic Two-Phase Poisson Problem](https://arxiv.org/pdf/2610.41690v3)
- [Syamlal et al., 2026, A Variational Lattice Boltzmann Approach to Quantum Computational Fluid Dynamics: Platform, Error Budget, and Verification](https://arxiv.org/pdf/2612.02030v1)
- [Blunt et al., 2022, A perspective on the current state-of-the-art of quantum computing for drug discovery applications](https://arxiv.org/pdf/2206.00551v2)
- [Erickson et al., 2026, Quantum computing at the MegaQuOp scale: lattice surgery resource estimates for a condensed matter application](https://arxiv.org/pdf/2611.41716v1)
- [Sharma and Lau, 2026, Reducing the arithmetic cost of quantum derivative pricing with language-model circuit design](https://arxiv.org/pdf/2611.04431v2)
- [He et al., 2026, Regularized Warm-Started Quantum Approximate Optimization and Conditions for Surpassing Classical Solvers on the Max-Cut Problem](https://arxiv.org/pdf/2603.10191v1)
- [Bermejo and Cerezo, 2026, Coherent-core simulation for quantum dynamics](https://arxiv.org/pdf/2612.17309v1)
- [Bermejo and Cerezo, 2026, Coherent-core simulation of out-of-time-order correlators](https://arxiv.org/pdf/2612.17283v1)
- [Zhao et al., 2024, Leapfrogging Sycamore](https://arxiv.org/pdf/2406.18889v1)
- [Sedrakyan et al., 2026, Quantum computational advantage in random-circuit sampling on IBM superconducting quantum computers](https://arxiv.org/pdf/2609.28657v3)
- [Kim and Lee, 2026, PADO-Pauli](https://arxiv.org/pdf/2610.17755v1)
- [Wang et al., 2026, Classical reproduction of quantum advantage experiments on thermalizing many-body dynamics](https://arxiv.org/pdf/2612.04039v1)
- [Penuel et al., 2024, Detailed assessment of calculating drag force with quantum computers](https://arxiv.org/pdf/2406.06323v4)
- [C. Liu et al., 2026, Encoding Choices and Fault-Tolerant Resource Estimates for Digital Quantum Hamiltonian Descent](https://arxiv.org/pdf/2607.16996v1)
- [Rudolph and Holmes, 2026, Exploiting system geometry and spatial Markovianity to simulate quantum circuits](https://arxiv.org/pdf/2612.06180v1)
- [Resolving Structure in Prethermal Floquet Dynamics with Precision Quantum Computation](https://arxiv.org/pdf/2607.24937v2)
- [Y. Liu et al., 2026, Fault-tolerant quantum simulation of diatomic molecule–surface reactive scattering on fitted potential energy surfaces](https://arxiv.org/pdf/2612.11020v1)
- [Cortes et al., 2026, Multi-Texture Hamiltonian Quantum Simulation](https://arxiv.org/pdf/2612.19634v1)

## 主表

発表日（初出）順。`発表日（初出）` は arXiv v1 の投稿日を優先し、arXivでないものはPDF本文の投稿日・会議提出月を使う。対象問題・対象サイズごとに1行へ分けた。
