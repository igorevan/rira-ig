# Bundle de exemplo do RIRA (Anterior à 2025 sem CID-10 nem CIAP-2) - Guia de Implementação do Registro de Regulação Assistencial (RIRA) da RNDS v1.0.0

## Exemplo Bundle: Bundle de exemplo do RIRA (Anterior à 2025 sem CID-10 nem CIAP-2)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "example-rira-anterior-2025-sem-cid-ciap",
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-12345",
    "value" : "AMB_271831370_0701172"
  },
  "type" : "document",
  "timestamp" : "2024-11-18T12:14:01-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:c1256970-5464-403d-99f9-f1ef1d1f81ea",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "c1256970-5464-403d-99f9-f1ef1d1f81ea",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRRegulacaoAssistencial"]
      },
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "RA"
        }]
      },
      "category" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
          "code" : "04"
        }]
      }],
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "18243548513"
        }
      },
      "date" : "2024-11-18",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "6450091"
        }
      }],
      "title" : "Regulação Assistencial",
      "event" : [{
        "code" : [{
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRStatusRegulacaoAssistencial",
            "code" : "pending"
          }]
        }],
        "period" : {
          "end" : "2024-03-02T14:18:43-03:00"
        },
        "detail" : [{
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
            "value" : "6689477"
          }
        },
        {
          "reference" : "urn:uuid:d457af6e-fdca-4fe2-9075-614483c334b3"
        }]
      }],
      "section" : [{
        "entry" : [{
          "reference" : "urn:uuid:764063e7-11d2-49f8-b450-d43b07a5771b"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:764063e7-11d2-49f8-b450-d43b07a5771b",
    "resource" : {
      "resourceType" : "Appointment",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRAgendamentoRegulacaoAssistencial"]
      },
      "status" : "proposed",
      "serviceCategory" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
          "code" : "04"
        }]
      }],
      "serviceType" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
          "code" : "0209010029"
        }]
      }],
      "specialty" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
          "code" : "225225"
        }]
      }],
      "appointmentType" : {
        "coding" : [{
          "system" : "http://hl7.org/fhir/request-priority",
          "code" : "routine"
        }]
      },
      "created" : "2024-03-02T14:18:43-03:00",
      "basedOn" : [{
        "reference" : "urn:uuid:d457af6e-fdca-4fe2-9075-614483c334b3"
      }],
      "participant" : [{
        "type" : [{
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoParticipante",
            "code" : "PCT"
          }]
        }],
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
            "value" : "18243548513"
          }
        },
        "status" : "accepted"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:d457af6e-fdca-4fe2-9075-614483c334b3",
    "resource" : {
      "resourceType" : "ServiceRequest",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRRequisicaoRegulacaoAssistencial"]
      },
      "status" : "active",
      "intent" : "proposal",
      "category" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
          "code" : "04"
        }]
      }],
      "priority" : "routine",
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
          "code" : "0209010029"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "18243548513"
        }
      },
      "authoredOn" : "2024-03-02T14:18:43-03:00",
      "requester" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "6994547"
        }
      },
      "performerType" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
          "code" : "225225"
        }]
      }
    }
  }]
}

```
