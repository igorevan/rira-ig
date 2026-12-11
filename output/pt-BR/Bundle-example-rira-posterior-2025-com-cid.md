# Bundle de exemplo do RIRA (Posterior a 2025 com CID-10) - Guia de Implementação do Registro de Regulação Assistencial (RIRA) da RNDS v1.0.0

## Exemplo Bundle: Bundle de exemplo do RIRA (Posterior a 2025 com CID-10)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "example-rira-posterior-2025-com-cid",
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
          "value" : "00574756280"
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
          "reference" : "urn:uuid:83071785-f70e-4437-a58f-16b14e1d46aa"
        }]
      }],
      "section" : [{
        "entry" : [{
          "reference" : "urn:uuid:48cc5795-8750-435f-ad90-b3fc63bcd870"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:48cc5795-8750-435f-ad90-b3fc63bcd870",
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
      "reasonReference" : [{
        "reference" : "urn:uuid:05e43bc8-3330-406c-ab8b-a114708eac07"
      }],
      "created" : "2024-03-02T14:18:43-03:00",
      "basedOn" : [{
        "reference" : "urn:uuid:83071785-f70e-4437-a58f-16b14e1d46aa"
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
            "value" : "00574756280"
          }
        },
        "status" : "accepted"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:83071785-f70e-4437-a58f-16b14e1d46aa",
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
          "value" : "00574756280"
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
      },
      "reasonReference" : [{
        "reference" : "urn:uuid:05e43bc8-3330-406c-ab8b-a114708eac07"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:05e43bc8-3330-406c-ab8b-a114708eac07",
    "resource" : {
      "resourceType" : "Condition",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "code" : "K922"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "00574756280"
        }
      }
    }
  }]
}

```
