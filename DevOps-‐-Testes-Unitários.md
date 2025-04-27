<html>
<body>
<!--StartFragment--><h1 data-start="174" data-end="240" class="">📚 DevOps - Testes Automatizados: Testes Unitários para Services</h1>
<h2 data-start="242" data-end="259" class="">🔎 Visão Geral</h2>
<h3 data-start="261" data-end="273" class="">Conceito</h3>
<p data-start="274" data-end="519" class="">Testes unitários garantem a validação isolada e segura da lógica de negócio das classes de Service, utilizando práticas modernas de desenvolvimento orientado a testes (TDD/BDD).<br data-start="451" data-end="454">
Cada método de negócio relevante deve possuir cobertura adequada.</p>
<h3 data-start="521" data-end="550" class="">Relevância para o projeto</h3>
<ul data-start="551" data-end="747">
<li data-start="551" data-end="588" class="">
<p data-start="553" data-end="588" class="">Confiança nas alterações de código.</p>
</li>
<li data-start="589" data-end="632" class="">
<p data-start="591" data-end="632" class="">Documentação viva da lógica implementada.</p>
</li>
<li data-start="633" data-end="674" class="">
<p data-start="635" data-end="674" class="">Detecção precoce de erros e regressões.</p>
</li>
<li data-start="675" data-end="714" class="">
<p data-start="677" data-end="714" class="">Facilidade para refatorações seguras.</p>
</li>
<li data-start="715" data-end="747" class="">
<p data-start="717" data-end="747" class="">Redução de falhas em produção.</p>
</li>
</ul>
<hr data-start="749" data-end="752" class="">
<h2 data-start="754" data-end="774" class="">🛠️ Implementação</h2>
<h3 data-start="776" data-end="805" class="">Stack de Testes Utilizada</h3>
<ul data-start="806" data-end="1003">
<li data-start="806" data-end="844" class="">
<p data-start="808" data-end="844" class=""><strong data-start="808" data-end="819">JUnit 5</strong> (<code data-start="821" data-end="828">@Test</code>, <code data-start="830" data-end="843">@BeforeEach</code>)</p>
</li>
<li data-start="845" data-end="902" class="">
<p data-start="847" data-end="902" class=""><strong data-start="847" data-end="858">Mockito</strong> (<code data-start="860" data-end="867">@Mock</code>, <code data-start="869" data-end="883">@InjectMocks</code>, <code data-start="885" data-end="891">when</code>, <code data-start="893" data-end="901">verify</code>)</p>
</li>
<li data-start="903" data-end="945" class="">
<p data-start="905" data-end="945" class=""><strong data-start="905" data-end="916">AssertJ</strong> ou asserções padrão do JUnit</p>
</li>
<li data-start="946" data-end="1003" class="">
<p data-start="948" data-end="1003" class=""><strong data-start="948" data-end="976">Spring Boot Starter Test</strong> como dependência principal</p>
</li>
</ul>
<h3 data-start="1005" data-end="1034" class="">Dependências no <code data-start="1025" data-end="1034">pom.xml</code></h3>
<pre class="overflow-visible!" data-start="1035" data-end="1327"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">xml</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Editar</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-xml"><span><span><span class="hljs-tag">&lt;<span class="hljs-name">dependency</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">groupId</span></span></span><span>&gt;org.springframework.boot</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">groupId</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">artifactId</span></span></span><span>&gt;spring-boot-starter-test</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">artifactId</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">scope</span></span></span><span>&gt;test</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">scope</span></span></span><span>&gt;
</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">dependency</span></span></span><span>&gt;

</span><span><span class="hljs-tag">&lt;<span class="hljs-name">dependency</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">groupId</span></span></span><span>&gt;org.mockito</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">groupId</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">artifactId</span></span></span><span>&gt;mockito-core</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">artifactId</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">scope</span></span></span><span>&gt;test</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">scope</span></span></span><span>&gt;
</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">dependency</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<hr data-start="1329" data-end="1332" class="">
<h3 data-start="1334" data-end="1368" class="">Estrutura de um Teste Unitário</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Fase | O que fazer
-- | --
Arrange | Configurar mocks, entradas e expectativas
Act | Executar o método a ser testado
Assert | Verificar se o comportamento esperado ocorreu

</div></div>
<hr data-start="1735" data-end="1738" class="">
<h3 data-start="1740" data-end="1759" class="">Exemplo Prático</h3>
<p data-start="1760" data-end="1830" class="">Testando o método <code data-start="1778" data-end="1804">enviarEmailSenhaResetada</code> da classe <code data-start="1815" data-end="1829">EmailService</code>:</p>
<pre class="overflow-visible!" data-start="1831" data-end="3150"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">java</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Editar</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">package</span></span><span> com.quantum.stratify.services;

</span><span><span class="hljs-keyword">import</span></span><span> org.junit.jupiter.api.BeforeEach;
</span><span><span class="hljs-keyword">import</span></span><span> org.junit.jupiter.api.Test;
</span><span><span class="hljs-keyword">import</span></span><span> org.mockito.ArgumentCaptor;
</span><span><span class="hljs-keyword">import</span></span><span> org.springframework.mail.SimpleMailMessage;
</span><span><span class="hljs-keyword">import</span></span><span> org.springframework.mail.javamail.JavaMailSender;

</span><span><span class="hljs-keyword">import</span></span><span> </span><span><span class="hljs-keyword">static</span></span><span> org.mockito.Mockito.*;
</span><span><span class="hljs-keyword">import</span></span><span> </span><span><span class="hljs-keyword">static</span></span><span> org.junit.jupiter.api.Assertions.*;

</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">EmailServiceTest</span></span><span> {

    </span><span><span class="hljs-keyword">private</span></span><span> JavaMailSender mailSender;
    </span><span><span class="hljs-keyword">private</span></span><span> EmailService emailService;

    </span><span><span class="hljs-meta">@BeforeEach</span></span><span>
    </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">setUp</span></span><span><span class="hljs-params">()</span></span><span> {
        mailSender = mock(JavaMailSender.class);
        emailService = </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-title class_">EmailService</span></span><span>(mailSender);
    }

    </span><span><span class="hljs-meta">@Test</span></span><span>
    </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">deveEnviarEmailDeResetDeSenhaComSucesso</span></span><span><span class="hljs-params">()</span></span><span> {
        </span><span><span class="hljs-comment">// Arrange</span></span><span>
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">destino</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"usuario@teste.com"</span></span><span>;
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">novaSenha</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"Senha123@"</span></span><span>;
        ArgumentCaptor&lt;SimpleMailMessage&gt; captor = ArgumentCaptor.forClass(SimpleMailMessage.class);

        </span><span><span class="hljs-comment">// Act</span></span><span>
        emailService.enviarEmailSenhaResetada(destino, novaSenha);

        </span><span><span class="hljs-comment">// Assert</span></span><span>
        verify(mailSender, times(</span><span><span class="hljs-number">1</span></span><span>)).send(captor.capture());
        </span><span><span class="hljs-type">SimpleMailMessage</span></span><span> </span><span><span class="hljs-variable">mensagemEnviada</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> captor.getValue();

        assertEquals(destino, mensagemEnviada.getTo()[</span><span><span class="hljs-number">0</span></span><span>]);
        assertEquals(</span><span><span class="hljs-string">"Reset de senha - Stratify"</span></span><span>, mensagemEnviada.getSubject());
        assertTrue(mensagemEnviada.getText().contains(novaSenha));
    }
}
</span></span></code></div></div></pre>
<hr data-start="3152" data-end="3155" class="">
<h3 data-start="3157" data-end="3198" class="">Regras Gerais para Testes de Services</h3>
<ul data-start="3199" data-end="3648">
<li data-start="3199" data-end="3236" class="">
<p data-start="3201" data-end="3236" class="">Isolar dependências usando <code data-start="3228" data-end="3235">@Mock</code>.</p>
</li>
<li data-start="3237" data-end="3331" class="">
<p data-start="3239" data-end="3331" class="">Não testar repositórios (<code data-start="3264" data-end="3279">JpaRepository</code>) — isso é responsabilidade de testes de integração.</p>
</li>
<li data-start="3332" data-end="3498" class="">
<p data-start="3334" data-end="3417" class="">Nome dos métodos de teste deve ser descritivo (em português ou inglês padronizado):</p>
<ul data-start="3420" data-end="3498">
<li data-start="3420" data-end="3458" class="">
<p data-start="3422" data-end="3458" class=""><code data-start="3422" data-end="3458">deveCalcularTempoMedioPorProjeto()</code></p>
</li>
<li data-start="3461" data-end="3498" class="">
<p data-start="3463" data-end="3498" class=""><code data-start="3463" data-end="3498">shouldReturnProjectListByUserId()</code></p>
</li>
</ul>
</li>
<li data-start="3499" data-end="3583" class="">
<p data-start="3501" data-end="3583" class="">Cobrir <strong data-start="3508" data-end="3528">fluxos positivos</strong> (retornos corretos) e <strong data-start="3551" data-end="3571">fluxos negativos</strong> (exceções).</p>
</li>
<li data-start="3584" data-end="3648" class="">
<p data-start="3586" data-end="3648" class="">Evitar chamadas reais a banco de dados ou SMTP — apenas mocks.</p>
</li>
</ul>
<hr data-start="3650" data-end="3653" class="">
<h3 data-start="3655" data-end="3703" class="">Checklist de Qualidade para Testes Unitários</h3>
<ul class="contains-task-list" data-start="3704" data-end="3950">
<li data-start="3704" data-end="3738" class="">
<p data-start="3710" data-end="3738" class=""><input disabled="" type="checkbox" checked=""> Service testado isoladamente</p>
</li>
<li data-start="3739" data-end="3774" class="">
<p data-start="3745" data-end="3774" class=""><input disabled="" type="checkbox" checked=""> Mocks utilizados corretamente</p>
</li>
<li data-start="3775" data-end="3814" class="">
<p data-start="3781" data-end="3814" class=""><input disabled="" type="checkbox" checked=""> Verificações (<code data-start="3795" data-end="3803">verify</code>) aplicadas</p>
</li>
<li data-start="3815" data-end="3866" class="">
<p data-start="3821" data-end="3866" class=""><input disabled="" type="checkbox" checked=""> Todos os fluxos de regras de negócio cobertos</p>
</li>
<li data-start="3867" data-end="3909" class="">
<p data-start="3873" data-end="3909" class=""><input disabled="" type="checkbox" checked=""> Nome dos métodos de teste descritivo</p>
</li>
<li data-start="3910" data-end="3950" class="">
<p data-start="3916" data-end="3950" class=""><input disabled="" type="checkbox" checked=""> Código de teste limpo e organizado</p>
</li>
</ul>
<hr data-start="3952" data-end="3955" class="">
<h3 data-start="3957" data-end="3985" class="">Boas Práticas Adicionais</h3>
<ul data-start="3986" data-end="4199">
<li data-start="3986" data-end="4065" class="">
<p data-start="3988" data-end="4065" class="">Usar <code data-start="3993" data-end="4030">@ExtendWith(MockitoExtension.class)</code> para simplificar mocks (opcional).</p>
</li>
<li data-start="4066" data-end="4132" class="">
<p data-start="4068" data-end="4132" class="">Utilizar <code data-start="4077" data-end="4091">@DisplayName</code> para tornar os testes mais documentados.</p>
</li>
<li data-start="4133" data-end="4199" class="">
<p data-start="4135" data-end="4199" class="">Priorizar testes de <strong data-start="4155" data-end="4172">comportamento</strong> além de apenas <strong data-start="4188" data-end="4198">estado</strong>.</p>
</li>
</ul>
<hr data-start="4201" data-end="4204" class="">
<h3 data-start="4206" data-end="4248" class="">Diagrama de Fluxo de um Teste Unitário</h3>
<pre class="overflow-visible!" data-start="4249" data-end="4578"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">mermaid</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Editar</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart TD
    A[Início do Teste Unitário] --&gt; B[Arrange: Configurações e Mocks]
    B --&gt; C[Act: Execução do método testado]
    C --&gt; D[Assert: Verificação dos resultados]
    D --&gt; E{Resultado esperado?}
    E -- Sim --&gt; F[Teste passa ✅]
    E -- Não --&gt; G[Teste falha ❌]
    F --&gt; H[Fim do Teste]
    G --&gt; H
</span></code></div></div></pre>
<hr data-start="4580" data-end="4583" class="">
<h2 data-start="4585" data-end="4627" class="">💬 Exemplos de Implementação no Projeto</h2>
<ul data-start="4628" data-end="4710">
<li data-start="4628" data-end="4648" class="">
<p data-start="4630" data-end="4648" class=""><code data-start="4630" data-end="4648">EmailServiceTest</code></p>
</li>
<li data-start="4649" data-end="4687" class="">
<p data-start="4651" data-end="4687" class=""><code data-start="4651" data-end="4687">FatoEficienciaUserStoryServiceTest</code></p>
</li>
<li data-start="4688" data-end="4710" class="">
<p data-start="4690" data-end="4710" class=""><code data-start="4690" data-end="4710">UsuarioServiceTest</code></p>
</li>
</ul>
<hr data-start="4712" data-end="4715" class="">
<h2 data-start="4717" data-end="4748" class="">🚀 Benefícios para o Projeto</h2>
<ul data-start="4749" data-end="4905">
<li data-start="4749" data-end="4779" class="">
<p data-start="4751" data-end="4779" class="">Maior confiança em releases.</p>
</li>
<li data-start="4780" data-end="4823" class="">
<p data-start="4782" data-end="4823" class="">Documentação viva da lógica implementada.</p>
</li>
<li data-start="4824" data-end="4872" class="">
<p data-start="4826" data-end="4872" class="">Facilidade na manutenção e expansão do código.</p>
</li>
<li data-start="4873" data-end="4905" class="">
<p data-start="4875" data-end="4905" class="">Redução de falhas em produção.</p>
</li>
</ul>
<hr data-start="4907" data-end="4910" class="">
<h2 data-start="4912" data-end="4939" class="">📢 Observação Importante</h2>
<p data-start="4940" data-end="5083" class="">Para regras de negócio mais complexas, crie <strong data-start="4984" data-end="5024">um teste para cada cenário relevante</strong>, assegurando cobertura ampla dos comportamentos possíveis.</p>
<hr data-start="5085" data-end="5088" class="">
<h1 data-start="5090" data-end="5114" class="">💬 Em caso de dúvidas:</h1>
<ul data-start="5115" data-end="5213">
<li data-start="5115" data-end="5160" class="">
<p data-start="5117" data-end="5160" class="">Consulte exemplos de testes no repositório.</p>
</li>
<li data-start="5161" data-end="5213" class="">
<p data-start="5163" data-end="5213" class="">Fale com o time de arquitetura no canal <strong data-start="5203" data-end="5212">#devs</strong>.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>