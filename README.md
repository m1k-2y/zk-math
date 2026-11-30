# zk-math

영지식증명(Zero-Knowledge Proof)의 수학적 기초를 공부하고 Rust로 직접 구현하는 개인 학습 프로젝트입니다.

수학 개념을 먼저 이해하고, 작은 함수와 테스트로 검증하며 주차별로 확장합니다.

## Progress

| Week | Topic | Implementation |
| --- | --- | --- |
| 1 | 모듈러 연산과 합동식 | `normalize`, `mod_add`, `mod_sub`, `mod_mul`, `verify_congruence` |
| 2 | 최대공약수와 유클리드 알고리즘 | `gcd` |

## Run

Rust와 Cargo가 설치된 환경에서:

```bash
cargo run
cargo test
```

`cargo run`은 현재 Week 1 예제를 실행하고, `cargo test`는 구현된 단위 테스트를 실행합니다.

## Structure

```text
src/
├── main.rs
├── week1/
│   ├── mod.rs
│   └── modular.rs
└── week2/
    ├── mod.rs
    └── gcd.rs
```

앞으로 정수론 학습과 함께 유한체, 다항식, 산술회로, R1CS 등으로 확장할 예정입니다.
