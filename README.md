# MusicRec
Recomendador e reprodutor de música baseado em atividade

Author: Hugo Portela

## Visão Geral
A escolha da música na maioria das vezes depende da sua atividade atual. Se um reprodutor de música consegue detectar a atividade de um usuário e recomendar/tocar uma música com base nela, o engajamento do usuário é reduzido. O MusicRec é um aplicativo Android sensível ao contexto que determina se um usuário está dirigindo, se exercitando, relaxando, etc., e modifica a playlist do usuário de acordo.

## Etapas e requisitos de instalação
O projeto foi desenvolvido na versão mais recente do Android Studio no Mac.

Minimum requirements:
- API do Android nível 23
- Versão do JDK: jdk1.8.0_91.jdk
- Versão do Gradle: 2.14.1

Dependências e bibliotecas externas:
- Serviços do Google Play: 9.0.2
- Kitat Android: 4.4

Para executar o aplicativo localmente, baixe o código-fonte e importe-o para o Android Studio. Em seguida, compile e execute o middleware como mostrado na captura de tela em um emulador ou exporte-o como um APK para um dispositivo Android. Em seguida, execute o aplicativo de forma semelhante.

### Capturas de Tela
- A captura de tela a seguir mostra a configuração do Android Studio após a clonagem deste repositório: http://shahrajat.com/img/musicrec-android-studio.png


## Abordagem Implementada
- Reconhecimento de Atividade
 - Dirigindo : O serviço em segundo plano do aplicativo monitora continuamente a localização do usuário. Se a mudança nas coordenadas de localização nos últimos 10 segundos for substancial, é uma indicação clara de que o usuário está dirigindo.
 - Corrida : semelhante a dirigir, exceto que a mudança nas coordenadas de localização é menor.
 - Exercício : Supondo que o usuário mantenha o telefone no bolso enquanto se exercita, uma grande variação (oscilante?) na leitura do acelerômetro nos últimos 10 segundos indica movimento do usuário.
 - Estudando/Relaxando : Se o telefone estiver estável por um tempo (sem mudança de localização e leitura do acelerômetro) e possivelmente localizado na Biblioteca/Casa, então pode-se presumir com segurança que o usuário está estudando ou relaxando.
    Atualização 13/11/2016: Para maior precisão na detecção de atividades, a API de reconhecimento de atividades do Android é usada.
- Tocador de música
 - Banco de Dados de Músicas : Um arquivo XML local contendo uma lista de metadados básicos das músicas é lido e a interface do usuário é gerada dinamicamente a partir dele. Em um ambiente mais prático (ou serviço baseado em nuvem), o XML pode ser lido de um servidor remoto.
 - Seleção de músicas : Durante o uso inicial do Music Player pelo usuário, as músicas podem ser geradas aleatoriamente. No entanto, à medida que o usuário começa a interagir com o Music Player, o player aprende e começa a mapear o gênero da seleção manual para a atividade. Para um bom aluno, vários recursos mencionados acima podem ser usados, porém, nesta implementação, uma abordagem simplificada baseada na frequência do gênero é usada. Para permitir a adaptação do aplicativo em tempo de execução, o desenvolvedor não faz nenhuma suposição sobre a escolha da música para um usuário durante uma atividade. Isso significa que o histórico do usuário contendo Atividade --> Gêneros Frequentes é mantido.
 - Reprodução de música : Para focar nos principais aspectos de adaptação contextual e em tempo de execução, este recurso é implementado como uma ação simulada. O usuário ainda pode selecionar uma música da playlist e o mecanismo de recomendação reproduz a próxima música com base no usuário.

 Atualização 13/11/2016: Para maior precisão na detecção de atividades, a API de reconhecimento de atividades do Android é usada.

### Recursos implementados no aplicativo Foreground
   1. Analise XML bruto contendo metadados de músicas e preencha dinamicamente o elemento da interface do usuário.
   2. Use a API de localização do Android para detectar a localização atual do usuário.
   3. Encontre a leitura do acelerômetro usando sensores do telefone.
   4. Atualizar a preferência de gênero do usuário existente sempre que ele selecionar manualmente uma música.
   5. Armazene o histórico do usuário em um armazenamento persistente.
   6. Identifique a atividade do usuário com base nos fatores acima.
   7. Atualize a playlist dinamicamente com base na melhor estimativa da atividade atual.
   8. Separe o middleware do aplicativo em primeiro plano.

### Recursos implementados no aplicativo em segundo plano
   1. Detectar atividade atual do usuário no serviço.
   2. Método de API para interação com aplicativo em primeiro plano.
   3. O método da API retorna uma string para a atividade atual do usuário, conforme esperado por ele.

## Fluxo de aplicação e detalhes internos
   1. Quando o aplicativo é iniciado, a ordem padrão das músicas é exibida.
   2. O texto superior exibe a atividade detectada no momento e a preferência de gênero salva internamente pelo usuário.
   3. Assim que a atividade atual é detectada (ou alterada), a lista de reprodução é reordenada de modo que as principais músicas sejam do gênero correspondente àquela atividade.
   4. Sempre que o usuário seleciona manualmente uma música da lista, a preferência de gênero é atualizada instantaneamente. Isso também resulta na reordenação da playlist.
   5. A Snackbar na parte inferior exibe várias mensagens de eventos com base na interação do usuário com o aplicativo.

## Capturas de tela de amostra
<p align="center">
<kbd>
<img src="https://media.giphy.com/media/3o7TKLfkvWpX3PPWQ8/giphy.gif" border="3"/>
 </kbd>
<kbd>
  <img src="https://media.giphy.com/media/3o6Ztr0zyb96WVvVMA/giphy.gif" border="3"/>
 </kbd>
</p>
