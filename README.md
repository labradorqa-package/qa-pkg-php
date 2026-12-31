# qa-pkg-php

Composer 잠금 파일 형식별로 분석 결과가 맞는지 확인하는 시드입니다. 일부러 취약한 버전을 넣었으니 실제 서비스에 쓰지 마세요.

폴더마다 guzzlehttp/psr7 버전이 다릅니다.

| 폴더 | 확인하는 것 | psr7 버전 |
| --- | --- | --- |
| lock | Composer 2 가 만든 composer.lock | 1.7.0 |
| lock-composer1 | Composer 1 형식 composer.lock | 1.8.0 |
| lock-platform | php · ext-* 같은 실행 환경 조건이 섞여 있음 | 1.8.1 |
| nolock | composer.lock 없이 버전 고정 | 1.8.2 |

공통으로 league/flysystem 1.1.3 · twig/twig 2.14.6 · monolog 2.3.0 과 하위 패키지, 개발용 squizlabs/php_codesniffer 3.5.8 이 나와야 합니다. twig 와 symfony 는 버전 앞에 `v` 가 붙습니다. php · ext-* 는 패키지가 아니라서 나오면 안 됩니다. nolock 은 파일에 적힌 패키지만 정답입니다.

전체 정답은 `expected.json` 에 있습니다.

    python3 tools/check.py <스캔 결과 zip 또는 libraryOutput.json> [--no-dev]
