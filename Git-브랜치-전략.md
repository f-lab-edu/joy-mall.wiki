작성자: hmmini <br>
작성일: 23. 03. 17

## Git-Flow 전략 소개

프로젝트의 버전 관리 및 협업을 위해 Git-Flow 전략을 채택하였습니다. Git-Flow는 Vincent Driessen이 제안한 모델로, 효율적인 소프트웨어 개발을 위한 브랜치 관리 전략입니다. 이 전략은 기능 개발, 릴리스 준비, 유지보수 등 프로젝트의 다양한 단계를 명확하게 구분하여 관리할 수 있도록 도와줍니다.

## Git-Flow의 주요 브랜치

<img width="1020" alt="image" src="https://github.com/f-lab-edu/joy-mall/assets/59166263/06ab0ce6-e13d-493d-88b5-bda6da3a1bc5">

- **master**: 제품으로 출시될 수 있는 브랜치입니다. 릴리스 이력을 관리하기 위해 사용됩니다.
- **develop**: 다음 출시 버전을 개발하는 브랜치입니다. 기능 개발 및 버그 수정이 이루어지며, 모든 변경사항은 이 브랜치에 병합됩니다.
- **feature**: 새로운 기능 개발이나 실험적인 작업을 위한 브랜치입니다. 각 기능 개발이 완료되면 `develop` 브랜치로 병합됩니다.
- **release**: 이 브랜치는 준비 중인 릴리스의 최종 버그 수정 및 문서 작업 등을 위해 사용됩니다. 준비가 완료되면 `master`와 `develop` 브랜치에 병합됩니다.
- **hotfix**: 이미 출시된 버전에서 발생한 긴급한 버그를 수정하기 위한 브랜치입니다. 수정이 완료되면 `master`와 `develop` 브랜치에 병합됩니다.

## Git-Flow 사용 이유

Git-Flow 전략은 복잡한 프로젝트에서도 명확한 이해를 제공하며, 팀원 간의 협업을 용이하게 합니다. 각 단계별로 브랜치를 분리함으로써, 작업의 독립성을 보장하고, 충돌을 최소화할 수 있습니다. 또한, 릴리스 준비 과정을 체계적으로 관리할 수 있으며, 긴급한 문제 발생 시 신속하게 대응할 수 있는 구조를 갖추고 있습니다.

<br><hr><br>

## 커밋 규칙

> 
## 참고
[gitflow-workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)