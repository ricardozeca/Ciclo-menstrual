# Ciclo-menstrual

Meu ciclo ❤️

App de ciclo menstrual em português, pensado para celular. Registra a menstruação e os sintomas, estima a próxima data e mostra dicas para cada fase.

Funcionalidades
Registro de início e fim da menstruação com um toque
Registro diário de fluxo, sintomas, humor e anotações
Previsão da próxima menstruação, com margem de variação
Estimativa da janela fértil
Calendário e histórico
Dicas por fase do ciclo e alertas de quando procurar um médico
Como a previsão é calculada
Duração do ciclo: média dos últimos 6 intervalos entre 15 e 60 dias. Sem nenhum intervalo válido, usa 28 dias.
Duração da menstruação: média das últimas 6 registradas com data de fim. Sem esse dado, usa 5 dias.
Ovulação estimada: 14 dias antes da próxima menstruação prevista.
Janela fértil: de 5 dias antes até 1 dia depois da ovulação estimada.
Como usar

O app é um único arquivo, index.html, sem instalação nem etapa de build. Abra no navegador para testar.

Publicar na Vercel
Envie o index.html para este repositório.
Na Vercel, clique em Add New → Project e importe o repositório.
Clique em Deploy.

No celular, abra o link e use Adicionar à tela de início.

Privacidade

Na versão hospedada fora do Claude, os registros ficam apenas no navegador de quem usa (localStorage) e o app não os envia a nenhum servidor. Limpar os dados do navegador apaga os registros, e eles não passam de um aparelho ou endereço para outro.

As fontes são carregadas do Google Fonts.

Tecnologias

HTML, CSS e JavaScript puro.

Aviso

As datas são estimativas. Este app não serve como método contraceptivo e não faz diagnóstico. Procure um médico em caso de dor muito forte, sangramento intenso, desmaio, febre ou atraso persistente.
