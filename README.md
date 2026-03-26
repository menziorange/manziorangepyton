# manziorangepyton
pyton five
🎤 Conversa por Voz com ChatGPT usando Whisper e gTTS






🔹 Descrição

Este projeto demonstra como criar um sistema de conversa por voz multi-idiomas usando

Whisper da OpenAI para transcrição e tradução de fala;
ChatGPT para processamento de linguagem natural;
gTTS (Google Text-to-Speech) para sintetizar respostas em voz.

O sistema permite que você fale com o ChatGPT em diversos idiomas e receba respostas faladas, tornando a interação fluida e natural.

🔹 Funcionalidades
Transcrição de fala em texto com Whisper
Tradução e suporte a múltiplos idiomas
Processamento inteligente da pergunta via ChatGPT API
Síntese de resposta em voz com gTTS
Suporte a diferentes sotaques e ruídos de fundo
Experiência de conversa quase natural com IA
🔹 Tecnologias Utilizadas
Python 3.x
OpenAI Whisper – Reconhecimento automático de fala (ASR)
OpenAI ChatGPT API – Processamento de linguagem natural
gTTS – Text-to-Speech para resposta falada
Google Colab – Ambiente para execução do projeto
🔹 Como Usar
1️⃣ Configuração do Ambiente
Crie um ambiente Python 3.x ou use Google Colab.
Instale as dependências
pip install openai
pip install gtts
pip install sounddevice
pip install numpy
pip install scipy
pip install whisper
2️⃣ Configuração da API
Crie uma conta na OpenAI e obtenha a API Key.
Configure no código
import openai
openai.api_key = SUA_API_KEY
3️⃣ Executando o Projeto
Grave sua pergunta com microfone ou use arquivo de áudio.
O Whisper transcreve a fala para texto.
O ChatGPT gera a resposta em texto.
O gTTS converte a resposta para áudio e reproduz.
# Exemplo básico
import whisper
from gtts import gTTS
import openai

model = whisper.load_model(base)
result = model.transcribe(audio_usuario.wav)
pergunta = result[text]

resposta = openai.ChatCompletion.create(
    model=gpt-3.5-turbo,
    messages=[{role user, content pergunta}]
)

tts = gTTS(resposta.choices[0].message['content'], lang='pt')
tts.save(resposta.mp3)
🔹 Demonstração

Insira aqui prints do projeto no Colab, como

Gravação da voz do usuário
Transcrição pelo Whisper
Resposta do ChatGPT
Áudio gerado pelo gTTS

(Adicione imagens na pasta assets e utilize Markdown para exibir)

![Transcrição Whisper](assetstranscricao.png)
![Resposta ChatGPT](assetsresposta.png)
