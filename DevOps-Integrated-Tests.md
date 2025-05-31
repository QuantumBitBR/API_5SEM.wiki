# DevOps - Testes de Integração

## Visão Geral

### Conceito  
O teste de integração é um nível de teste de software que verifica a interação entre diferentes módulos, componentes ou sistemas para garantir que eles funcionem corretamente quando combinados. Ele ocorre após os testes unitários (que avaliam partes individuais do código) e antes dos testes de sistema (que verificam o software como um todo).

### Papéis e Deveres nos Testes de Integração 
- O desenvolvedor da task é responsável por criar os testes de integração.
- Caso o teste quebre durante o CI, o responsável pela correção é o autor do Pull Request (PR).

### Relevância para o Projeto  
- Garante confiança nas alterações de código.
- Funciona como documentação viva da lógica implementada.
- Detecta precocemente erros e regressões.
- Facilita refatorações seguras.
- Reduz falhas em produção.

---

## Implementação

### Stack de Testes Utilizada
O teste de integração  utiliza a seguinte stack:

JUnit 5 (anotações @Test e suporte a testes Spring)

Spring Boot Test (para configuração do contexto Spring)

WebTestClient (para chamadas HTTP reativas)

AssertJ (para assertions avançadas)

Spring SQL Support (anotações @Sql para scripts de banco de dados)

### Dependências no `pom.xml`
<dependencies>
    <!-- Spring Boot Starter Test (inclui JUnit 5, AssertJ, Mockito, etc.) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- WebFlux para WebTestClient -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webflux</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Banco de dados em memória para testes -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>


<html>
<body>
<!--StartFragment--><html><head></head><body>
Fase | Ação
-- | --
Arrange | Configurar mocks, entradas e expectativas
Act | Executar o método a ser testado
Assert | Verificar se o comportamento esperado ocorreu

</body></html><!--EndFragment-->
</body>
</html>



package com.quantum.stratify.integracao;

import java.util.List;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.reactive.AutoConfigureWebTestClient;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.jdbc.Sql;
import org.springframework.test.web.reactive.server.WebTestClient;

import com.quantum.stratify.web.dtos.PercentualStatusUsuarioDTO;
import com.quantum.stratify.web.dtos.TotalCardsDTO;
@AutoConfigureWebTestClient
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Sql(scripts = {"resources/sql/userStories/delete.sql", "resources/sql/userStories/insert.sql"}, executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
@Sql(scripts = "resources/sql/userStories/delete.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
class UserStoryIT {

    @Autowired
    WebTestClient testClient;

     @Test
    void getTotalCards_status200(){
        TotalCardsDTO responseBody = testClient.get()
                .uri("/userStory/total-cards")
                .exchange()
                .expectStatus().isOk()
                .expectBody(TotalCardsDTO.class)
                .returnResult()
                .getResponseBody();

        org.assertj.core.api.Assertions.assertThat(responseBody).isNotNull();
        if (responseBody != null) {
            org.assertj.core.api.Assertions.assertThat(responseBody.quantidadeUserStories()).isEqualTo(1);
        }


    }

    @Test
    void getPercentualStatus_status200(){
        List<PercentualStatusUsuarioDTO> responseBody = testClient.get()
                .uri("/userStory/percentual-por-status")
                .exchange()
                .expectStatus().isOk()
                .expectBodyList(PercentualStatusUsuarioDTO.class)
                .returnResult()
                .getResponseBody();

        org.assertj.core.api.Assertions.assertThat(responseBody).isNotNull();
        if (responseBody != null) {
            org.assertj.core.api.Assertions.assertThat(responseBody).hasSize(1);
        }
    }

    
}



Regras Gerais para Testes de Integração
Configuração do Ambiente de Teste
@SpringBootTest deve ser usado para carregar o contexto completo da aplicação

WebEnvironment.RANDOM_PORT para evitar conflitos de porta em execução paralela

@Sql para gerenciamento do estado do banco de dados:

java
@Sql(scripts = {"cleanup.sql", "seed-data.sql"}, 
     executionPhase = BEFORE_TEST_METHOD)
@Sql(scripts = "cleanup.sql", 
     executionPhase = AFTER_TEST_METHOD)

Nome dos métodos de teste deve ser descritivo e padronizado (português ou inglês):

deveCalcularTempoMedioPorProjeto()

shouldReturnProjectListByUserId()




flowchart TD
    A[Início do Teste Unitário] --> B[Arrange: Configurações e Mocks]
    B --> C[Act: Execução do método testado]
    C --> D[Assert: Verificação dos resultados]
    D --> E{Resultado esperado?}
    E -- Sim --> F[Teste passa ✅]
    E -- Não --> G[Teste falha ❌]
    F --> H[Fim do Teste]
    G --> H



Exemplos de Implementação no Projeto
UserStoryIT.java



Benefícios para o Projeto</h2>
<ul>
<li>
<p>Maior confiança em releases.</p>
</li>
<li>
<p>Documentação viva da lógica implementada.</p>
</li>
<li>
<p>Facilidade na manutenção e expansão do código.</p>
</li>
<li>
<p>Redução de falhas em produção.</p>
</li>
</ul>
<hr>
<h2>Observação Importante</h2>
<p>Para regras de negócio mais complexas, crie <strong>um teste para cada cenário relevante</strong>, assegurando cobertura ampla dos comportamentos possíveis. Caso exija dúvidas sobre a criação de cenários relevantes, consultar o PO.</p>
<hr>
<h1>Testes Unitários no Frontend com Vitest</h1>
<h2>🔍 Por que executar esses testes?</h2>
<ul>
<li>
<p>As requisições aos serviços de backend sejam chamadas corretamente</p>
</li>
<li>
<p>Os parâmetros enviados estão completos e no formato esperado</p>
</li>
<li>
<p>A lógica de cada serviço esteja funcionando de forma isolada e previsível</p>
</li>
<li>
<p>Refatorar com segurança, sem medo de quebrar a integração frontend-backend</p>
</li>
</ul>
<h2>🛠️ Tecnologias Utilizadas</h2>
<ul>
<li>
<p>Vitest</p>
</li>
<li>
<p>vi.mock()</p>
</li>
</ul>
<h2>📁 Estrutura de Pastas Recomendadas</h2>
<pre><code>src/
├── services/
│   ├── AverageTimeService.ts
│   └── StatusService.ts

tests/
└── services/
    ├── AverageTimeService.spec.ts
    └── StatusService.spec.ts
</code></pre>
<h2>🔪 Exemplos de Testes com Vitest</h2>
<h3><code inline="">AverageTimeService.spec.ts</code></h3>
<pre><code class="language-ts">import { describe, it, expect, vi, beforeEach } from 'vitest'
import AverageTimeService from '@/services/AverageTimeService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () =&gt; ({
  api: { get: vi.fn() }
}))

describe('AverageTimeService', () =&gt; {
  beforeEach(() =&gt; { vi.clearAllMocks() })

  it('deve buscar tempo médio com os parâmetros corretos', async () =&gt; {
    (api.get as any).mockResolvedValue({ data: { tempoMedio: 4.5 } })

    const result = await AverageTimeService.getAverageTime(1, 2)

    expect(api.get).toHaveBeenCalledWith('/fatoeficiencia/tempo-medio', {
      params: { projetoId: 1, usuarioId: 2 }
    })
    expect(result.tempoMedio).toBe(4.5)
  })
})
</code></pre>
<h3><code inline="">StatusService.spec.ts</code></h3>
<pre><code class="language-ts">import { describe, it, expect, vi, beforeEach } from 'vitest'
import StatusService from '@/services/StatusService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () =&gt; ({
  api: { get: vi.fn() }
}))

describe('StatusService', () =&gt; {
  beforeEach(() =&gt; { vi.clearAllMocks() })

  it('deve buscar percentual por status com projeto e usuário', async () =&gt; {
    const mockData = [{ nomeStatus: 'Em Andamento', percentual: 70 }]
    ;(api.get as any).mockResolvedValue({ data: mockData })

    const result = await StatusService.quantityPerStatus(10, 20)

    expect(api.get).toHaveBeenCalledWith('/userStory/percentual-por-status', {
      params: { projetoId: 10, usuarioId: 20 }
    })
    expect(result).toEqual(mockData)
  })
})
</code></pre>
<h2>⚖️ Como configurar o projeto para usar o Vitest</h2>
<h3>1. Instale as dependências:</h3>
<pre><code class="language-bash">npm install -D vitest @vitest/ui
</code></pre>
<h3>2. Configure o <code inline="">vite.config.ts</code>:</h3>
<pre><code class="language-ts">import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  test: {
    globals: true,
    environment: 'jsdom',
    coverage: {
      reporter: ['text', 'json', 'html']
    }
  }
})
</code></pre>
<h3>3. Adicione os scripts no <code inline="">package.json</code>:</h3>
<pre><code class="language-json">"scripts": {
  "test": "vitest",
  "test:ui": "vitest --ui"
}
</code></pre>
<h3>4. Rode os testes:</h3>
<pre><code class="language-bash">
npm install -D vitest @vitest/ui @vitejs/plugin-vue
npm install -D @vitest/coverage-v8
npm run test
<ul>








