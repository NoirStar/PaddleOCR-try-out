# PaddleOCR-try-out

## Windows C++ Demo 기록

이 저장소는 PaddleOCR 공식 문서([Deploy OCR on Windows C++](https://www.paddleocr.ai/latest/en/version3.x/deployment/cpp/OCR_windows.html#21-compile-prediction-demo))를 따라 `deploy/cpp_infer` 데모를 직접 빌드/실행하며 기록한 결과를 보관합니다. `ppocr.exe`를 이용해 일본 간판 이미지 한 장을 인식했고, 생성된 JSON/시각화 결과를 포함했습니다.

## 🔧 환경

- OS: Windows 11 Pro 23H2 (x64)
- Compiler: MSVC 19.39 (Visual Studio 2022)
- CMake: 3.29
- vcpkg: 2024.08 (선택 사항)
- CPU 경로(FastDeploy 기본): ONNXRuntime + MKL; GPU 옵션은 이번 실험에서 사용하지 않음

## 📦 빌드 절차 요약

1. **PaddleOCR Clone**
   ```powershell
   git clone https://github.com/PaddlePaddle/PaddleOCR.git
   cd PaddleOCR/deploy/cpp_infer
   ```
2. **3rd-party 준비**: `third_party/` 폴더는 repo에 포함되어 있으며, FastDeploy에서 사용하는 `abseil`, `clipper`, `nlohmann` 등이 이미 동봉되어 있습니다.
3. **CMake Configure & Build**
   ```powershell
   cmake -B build -S . -DPADDLE_LIB=./third_party/install/paddle/x64_cpu \
       -DOPENCV_DIR=./third_party/install/opencv \
       -DWITH_GPU=OFF -DWITH_STATIC_LIB=OFF -DWITH_TENSORRT=OFF
   cmake --build build --config Release
   ```
4. **런타임 & 모델 준비**: 아래 "📥 모델 · DLL 다운로드" 절차를 따라 `build/Release` 하위에 필요한 자산을 채워주세요.

```
build/Release/
├── models/
│   ├── PP-OCRv5_mobile_det_infer
│   └── PP-OCRv5_mobile_rec_infer
├── paddle_inference.dll
├── mklml.dll
├── opencv_world470.dll
└── ...
```

> 💡 무거운 바이너리(DLL/모델)는 GitHub 용량 제한 때문에 저장소에서 제외했습니다. 꼭 공식 다운로드 절차를 통해 직접 내려받아 주세요.

## 📥 모델 · DLL 다운로드

대용량 자산은 저장소에 포함되어 있지 않습니다. PaddleOCR 공식 문서를 참고해 동일한 파일을 내려받은 뒤, 아래 경로에 배치하면 README의 명령만으로 재현할 수 있습니다.

1. **모델(Detection/Recognition)** — [Prepare models 가이드](https://www.paddleocr.ai/latest/en/version3.x/deployment/cpp/OCR.html#22-prepare-models)를 따라 `PP-OCRv5_mobile_det_infer`, `PP-OCRv5_mobile_rec_infer` 두 폴더를 내려받고 `build/Release/models/`에 압축을 풉니다.
2. **Windows 런타임 DLL** — [Compile prediction demo (Windows) 문서](https://www.paddleocr.ai/latest/en/version3.x/deployment/cpp/OCR_windows.html#21-compile-prediction-demo)에 안내된 Paddle Inference C++ CPU 패키지를 내려받아 `paddle_inference.dll/lib`, `mklml.dll/lib`, `iomp5.dll` 등을 `build/Release/`에 복사합니다. 동일 문서에서 OpenCV 패키지도 제공되니 `opencv_world470.dll`, `opencv_world470.dll.manifest` 등을 함께 복사합니다.
3. **환경 변수 체크** — 위 DLL들이 모두 `build/Release` 바로 아래에 놓여 있어야 `ppocr.exe` 실행 시 `PATH` 변경 없이 동작합니다.

## ▶️ 실행 명령

아래 PowerShell 명령을 그대로 사용했습니다 (라인 끝의 `^` 는 연속 기호).

```powershell
ppocr.exe ocr ^
  --input ".\image\2.png" ^
  --save_path ".\output" ^
  --text_detection_model_dir ".\models\PP-OCRv5_mobile_det_infer" ^
  --text_detection_model_name "PP-OCRv5_mobile_det" ^
  --text_recognition_model_dir ".\models\PP-OCRv5_mobile_rec_infer" ^
  --text_recognition_model_name "PP-OCRv5_mobile_rec" ^
  --text_rec_input_shape "3,48,320" ^
  --text_recognition_batch_size "1" ^
  --use_doc_orientation_classify false ^
  --use_doc_unwarping false ^
  --use_textline_orientation false ^
  --device cpu
```

## 📁 산출물 위치

대용량 빌드 디렉터리를 비우기 위해 입력/출력 샘플을 `samples/` 로 따로 옮겨두었습니다.

- 입력 이미지: [`samples/image/2.png`](samples/image/2.png)
- 결과 JSON: [`samples/output/2_res.json`](samples/output/2_res.json)
- 결과 시각화: [`samples/output/2_ocr_res_img.png`](samples/output/2_ocr_res_img.png)

`2_res.json`에는 `dt_polys`, `rec_texts`, `rec_scores` 등이 포함되어 있어 추후 ToriYomi 파이프라인으로 넘길 때 그대로 매핑할 수 있습니다.

## 📸 샘플

| 입력 이미지 | OCR 결과 (디텍션 + 인식) |
|-------------|--------------------------|
| ![Input ramen shop](samples/image/2.png) | ![OCR overlay](samples/output/2_ocr_res_img.png) |

- 녹색 간판의 "せんざいりょく / SENZAIRYOKU" 텍스트, 오른쪽 커튼의 "ラーメン" 등 다중 텍스트를 정확히 인식했습니다.
- JSON 결과에서 최고 확률 텍스트 일부:
  ```json
  "rec_texts": [
    "せんざいりょく",
    "POTENTIAL RAMEN",
    "ラーメン",
    "営業中",
    "自販機",
    ...
  ]
  ```

## 📝 메모

- FastDeploy가 제공하는 기본 전처리(Resize + Normalize)만으로도 간판 텍스트는 높은 점수로 추출되었습니다. 별도 필터는 적용하지 않았습니다.
- ToriYomi로 이식할 때는 `output/*.json` 구조를 참고해 `Token.boundingBox` 와 `Token.text`를 바로 매핑할 예정입니다.
- 추후 GPU 경로 테스트, batch size 2 이상 실험, doc preprocessor 활성화 등은 `TODO.md`에 추가할 계획입니다.

---

이 README와 함께 `deploy/cpp_infer` 전체 프로젝트를 커밋해 두면 이후 PaddleOCR 업스트림 변경과 비교하거나, ToriYomi에서 FastDeploy 파이프라인을 래핑할 때 참고 자료로 활용할 수 있습니다.
