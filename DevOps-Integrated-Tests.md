# DevOps - Testes de Integração

## Visão Geral

### Conceito  
O teste de integração é um nível de teste de software que verifica a interação entre diferentes módulos, componentes ou sistemas para garantir que eles funcionem corretamente quando combinados. Ele ocorre após os testes unitários (que avaliam partes individuais do código) e antes dos testes de sistema (que verificam o software como um todo).

### Papéis e Deveres nos Testes de Integração 
- O desenvolvedor da task é responsável por criar os testes de integração
- Caso o teste quebre durante o CI, o responsável pela correção é o autor do Pull Request (PR)

### Relevância para o Projeto  
- Garante confiança nas alterações de código
- Funciona como documentação viva da lógica implementada
- Detecta precocemente erros e regressões
- Facilita refatorações seguras
- Reduz falhas em produção

---

## Implementação

### Stack de Testes Utilizada
- JUnit 5 (anotações @Test e suporte a testes Spring)
- Spring Boot Test (para configuração do contexto Spring)
- WebTestClient (para chamadas HTTP reativas)
- AssertJ (para assertions avançadas)
- Spring SQL Support (anotações @Sql para scripts de banco de dados)

### Dependências no `pom.xml`
```xml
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


Fase | Ação
-- | --
Arrange | Configurar mocks, entradas e expectativas
Act | Executar o método a ser testado
Assert | Verificar se o comportamento esperado ocorreu





flowchart TD
    A[Início do Teste Unitário] --> B[Arrange: Configurações e Mocks]
    B --> C[Act: Execução do método testado]
    C --> D[Assert: Verificação dos resultados]
    D --> E{Resultado esperado?}
    E -- Sim --> F[Teste passa ✅]
    E -- Não --> G[Teste falha ❌]
    F --> H[Fim do Teste]
    G --> H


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

@Sql(scripts = {"cleanup.sql", "seed-data.sql"}, 
     executionPhase = BEFORE_TEST_METHOD)
@Sql(scripts = "cleanup.sql", 
     executionPhase = AFTER_TEST_METHOD)


Convenções
Nome dos métodos de teste deve ser descritivo e padronizado (português ou inglês):

deveCalcularTempoMedioPorProjeto()

shouldReturnProjectListByUserId()



Testes Unitários no Frontend com Vitest
🔍 Por que executar esses testes?
As requisições aos serviços de backend sejam chamadas corretamente

Os parâmetros enviados estão completos e no formato esperado

A lógica de cada serviço esteja funcionando de forma isolada e previsível

Refatorar com segurança, sem medo de quebrar a integração frontend-backend

🛠️ Tecnologias Utilizadas
Vitest

vi.mock()

📁 Estrutura de Pastas Recomendadas
src/
├── services/
│   ├── AverageTimeService.ts
│   └── StatusService.ts

tests/
└── services/
          └──unit 
              ├── AverageTimeIntegração.spec.ts
              └── LifeTimeIntegracao.spec.ts
🔪 Exemplos de Testes com Vitest:

import { describe, it, expect, vi, beforeEach } from 'vitest'
import AverageTimeService from '@/services/AverageTimeService'
import UserStoryService from '@/services/userStoryService'
import { api } from '@/services/apiConfig'

vi.mock('@/services/apiConfig', () => ({
  api: {
    get: vi.fn()
  }
}))

describe('Integração: AverageTimeService + UserStoryService', () => {
  beforeEach(() => {
    vi.clearAllMocks()
  })

  it('deve buscar tempo médio e total de cards e calcular eficiência', async () => {
    // Simula resposta do tempo médio
    ;(api.get as any)
      .mockResolvedValueOnce({ data: { tempoMedio: 5 } }) // AverageTimeService
      .mockResolvedValueOnce({ data: { total: 20 } }) // UserStoryService

    // Chamada para os dois serviços
    const tempoMedio = await AverageTimeService.getAverageTime(1, 2)
    const totalCards = await UserStoryService.getTotalCards(1, 2)

    // Simulação de cálculo de eficiência (exemplo simples)
    const eficiencia = totalCards.total / tempoMedio.tempoMedio

    // Verificações
    expect(api.get).toHaveBeenNthCalledWith(1, '/fatoeficiencia/media-tempo', {
      params: { projetoId: 1, usuarioId: 2 }
    })

    expect(api.get).toHaveBeenNthCalledWith(2, '/userStory/total-cards', {
      params: { idProjeto: 1, idUsuario: 2 }
    })

    expect(tempoMedio.tempoMedio).toBe(5)
    expect(totalCards.total).toBe(20)
    expect(eficiencia).toBe(4)
  })
})
