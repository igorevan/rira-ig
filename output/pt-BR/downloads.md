# Downloads - Guia de Implementação do Registro de Regulação Assistencial (RIRA) da RNDS v1.0.0

## Downloads

 Os arquivos desta página permitem utilizar as especificações deste Guia de Implementação (IG) no desenvolvimento e nos testes de sistemas integrados à RNDS. Além da consulta às páginas do guia, os artefatos computacionais permitem que ferramentas interpretem os perfis, as terminologias e as restrições publicadas, contribuindo para a padronização e para a identificação de inconsistências antes do envio dos dados. 

### Arquivos disponíveis

* Definições dos artefatos FHIR: Exemplos
  * Recursos de conformidade publicados neste IG, como perfis e extensões (`StructureDefinition`), sistemas de códigos (`CodeSystem`) e conjuntos de valores (`ValueSet`), conforme os artefatos disponíveis. Utilize-os para consultar e processar as regras computacionais do modelo.: Instâncias de recursos FHIR que ilustram o preenchimento e a organização das informações nos cenários apresentados pelo guia. Utilize-as como referência para compreender o modelo e preparar testes de integração.
  * * [Definições em XML (.zip)](../definitions.xml.zip)
* [Definições em JSON (.zip)](../definitions.json.zip)
* [Definições em Turtle/RDF (.zip)](../definitions.ttl.zip): * [Exemplos em XML (.zip)](../examples.xml.zip)
* [Exemplos em JSON (.zip)](../examples.json.zip)
* [Exemplos em Turtle/RDF (.zip)](../examples.ttl.zip)


### Package FHIR

 **Download para uso em ferramentas FHIR:** [`package.tgz`](../package.tgz) 

 A package reúne os artefatos computacionais do guia em um pacote padronizado, com recursos em JSON e metadados de identificação, versão e dependências no arquivo `package/package.json`. É a opção recomendada para carregar as definições deste IG em validadores e outras ferramentas compatíveis com pacotes FHIR. 

 Os arquivos `definitions.*.zip` permitem acessar as definições separadamente. A `package.tgz` acrescenta a organização e os metadados esperados pelas ferramentas de pacotes FHIR. Ela segue o formato de empacotamento NPM utilizado pelo ecossistema FHIR; seu conteúdo é uma especificação computacional, sem necessidade de executar uma aplicação Node.js. 

### Como utilizar a package no FHIR Validator

 O HL7 FHIR Validator permite verificar recursos contra a especificação FHIR e os perfis aplicáveis, incluindo cardinalidades, tipos de dados, restrições e vínculos com terminologias. Para iniciar: 

1. Instale uma versão do Java compatível com o validador e obtenha o[HL7 FHIR Validator](https://github.com/hapifhir/org.hl7.fhir.core/releases/latest)(arquivo`validator_cli.jar`).
1. Baixe a[package deste IG](../package.tgz)e mantenha o arquivo`.tgz`sem descompactar para utilizá-lo no comando abaixo.
1. Salve o recurso ou documento que deseja validar em um arquivo, por exemplo,`documento.json`. O validador também aceita recursos em XML.
1. No terminal, execute o comando a seguir, ajustando os caminhos dos arquivos. O exemplo considera os três arquivos na mesma pasta e utiliza FHIR R4 (Versão`4.0.1`).

```
java -jar validator_cli.jar documento.json -version 4.0.1 -ig package.tgz
```

 O parâmetro `-ig` carrega as definições do pacote. Os perfis declarados em `meta.profile` dos recursos são utilizados na validação quando suas definições estão disponíveis. 

 O arquivo local pode ser utilizado mesmo sem que esta package esteja disponível em um registro de pacotes. Contudo, o validador pode precisar de acesso à rede para obter a especificação base, resolver dependências e consultar terminologias. 

### Orientações para desenvolvimento e testes

*  **Controle as versões:** utilize o guia e a package correspondentes à versão adotada na integração. Registre a versão do IG, da package, do validador e das dependências para permitir a reprodução dos testes. 
*  **Adapte os exemplos ao cenário:** revise identificadores, códigos, datas e referências entre recursos. Os exemplos ilustram situações específicas e não substituem as regras e orientações do guia. 
*  **Preserve as definições oficiais:** não altere perfis, cardinalidades ou terminologias locais apenas para eliminar mensagens do validador. Corrija os dados ou a configuração e investigue eventuais divergências com a especificação. 
*  **Analise o resultado completo:** corrija os erros e avalie os avisos. Mensagens de perfil não encontrado, dependência ausente ou falha na consulta de terminologias indicam que parte da verificação pode não ter sido concluída. 

 **Atenção:** a validação local verifica as regras computacionais disponíveis e não garante, isoladamente, a aceitação do documento pela RNDS. Também devem ser atendidas as regras negociais, as orientações do modelo e os requisitos de credenciamento, autenticação e integração aplicáveis. A validação complementa os testes no ambiente de homologação e a leitura integral do guia. 

 **Referências:** [Validação de recursos FHIR](https://hl7.org/fhir/R4/validation.html), [Exemplo HL7 de validação com package local](https://hl7.org/fhir/uv/shc-vaccination/en/profiles.html) e [Especificação de pacotes FHIR](https://hl7.org/fhir/packages.html). 

