# AI 영상 자동 제작기 (베타)

대본만 넣으면 AI(Flux)가 이미지 만들고, MeloTTS 더빙 + SRT 자막 넣어서 mp4 완성해줘요!  
로컬 기반(자기 PC GPU 사용)이라 프라이버시 좋고 비용 0원입니다.

## 설치 방법 (RTX GPU 있는 사람 추천)

1. Python 3.10+ 설치  
2. Git clone https://github.com/jeenseok1454-lap/ai-video-maker.git  
3. ComfyUI 설치 (https://github.com/comfyanonymous/ComfyUI)  
4. Flux 모델 다운로드 (Hugging Face flux1-schnell)  
5. pip install -r requirements.txt  
6. python app.py → 브라우저 localhost:7860 열기

## GPU 최소 사양
- RTX 3060 12GB 이상 추천  
- VRAM 부족하면 fp8 모델 사용

## 베타테스트 중!
Forms로 피드백 부탁드려요: [https://forms.gle/rnNoVPaaUVGWr54u5]

질문 있으면 Issues 탭에 적어주세요!
