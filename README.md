# XTC Batch Converter

[한국어](README.md) | [English](README.en.md)

문서와 이미지를 전자책 단말기용 `.xtc` 파일로 한꺼번에 변환하는 Windows·macOS 데스크톱 앱입니다.

## 프로젝트 목적

기존 변환 엔진은 명령줄에서 파일마다 옵션을 지정해야 합니다. 폴더나 ZIP을 고르기만 하면 여러 형식을 한 번에 변환할 수 있도록 화면과 일괄 처리 기능을 만들었습니다.

## 주요 기능

- TXT, PDF, EPUB, PNG, JPG, GIF 변환
- 하위 폴더와 ZIP 내부 파일 자동 탐색
- 여러 이미지를 하나의 `.xtc`로 병합
- 전체·파일별 진행률과 로그
- 글꼴, 해상도, 여백, 줄 간격, 파일명 형식 설정

## 직접 만든 부분과 오픈소스

- 직접 만든 부분: Electron 화면, 파일 탐색, PDF·이미지 전처리, 일괄 변환 처리 (`toXtc_node/`)
- 변환 엔진: [bigbag/epub-to-xtc-converter](https://github.com/bigbag/epub-to-xtc-converter) (`toXtc_node/epub-to-xtc-converter/`, 해당 폴더의 LICENSE 적용)

## 기술 스택

Electron, Node.js, PDF.js, @napi-rs/canvas, GitHub Actions

## 진행도

- [x] 문서·이미지·ZIP 일괄 변환
- [x] Windows·macOS 빌드 구성

## TODO

- [ ] 변환 결과 자동 테스트
- [ ] 실패한 파일만 다시 변환

---

## 사용 방법

1. 원본 폴더 및 저장 폴더 선택
2. 폰트 및 변환 옵션 설정
3. `변환 시작` 버튼 클릭
4. 진행률 및 로그 확인
5. 변환 완료 후 `.xtc` 파일 확인

로그 영역에서 우클릭 시 전체 로그 복사 가능

---

## 개발자 가이드

### 설치
```bash
cd toXtc_node
npm install
npm install --prefix epub-to-xtc-converter/cli
```

### 실행과 빌드
```bash
npm start
npm run build-win
npm run build-mac
```
