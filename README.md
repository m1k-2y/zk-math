# zk-math

영지식증명(Zero-Knowledge Proof)의 수학적 기초를 공부하고 Rust로 직접 구현하는 개인 학습 프로젝트입니다.

수학 개념을 먼저 이해하고, 작은 함수와 단위 테스트로 검증합니다. 코드는 수학 주제별 라이브러리로 관리하고, 학습노트는 주차별로 정리합니다.

## Progress

| Week | Topic | Implementation |
| --- | --- | --- |
| 1 | 모듈러 연산과 합동식 | `number_theory::modular` — `normalize`, `mod_add`, `mod_sub`, `mod_mul`, `verify_congruence` |
| 2 | 최대공약수와 유클리드 알고리즘 | `number_theory::gcd` — `gcd` |

## Test

Rust와 Cargo가 설치된 환경에서:

```bash
cargo test
```

현재 10개의 단위 테스트가 있으며, 각 구현 파일 안에 테스트를 작성합니다. 이 프로젝트는 라이브러리이므로 `main.rs`나 `cargo run`은 사용하지 않습니다.

## Structure

```text
zk-math/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── src/
│   ├── lib.rs
│   └── number_theory/
│       ├── mod.rs
│       ├── modular.rs
│       └── gcd.rs
└── notes/
    ├── week01.tex
    ├── week01.pdf
    ├── week02.tex
    └── week02.pdf
```

- `src/lib.rs`: 라이브러리의 시작점
- `src/number_theory/`: 재사용 가능한 수학 함수와 테스트
- `notes/`: 주차별 LaTeX 학습노트와 PDF

앞으로 정수론 학습과 함께 유한체, 다항식, 산술회로, R1CS 등으로 확장할 예정입니다.
