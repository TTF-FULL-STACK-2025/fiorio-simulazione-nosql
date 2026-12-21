## Parte 1 – Query semplici (30 punti, 3 per esercizio)

1. Tutti i clienti di tier `gold`.

```json
{
  tier: "gold"
}
```

2. Clienti con età tra 25 e 40 anni (estremi inclusi) che abitano a `Milano` **oppure** `Roma`.

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        age: {
          $gte: 25,
          $lte: 40
        },
        $or: [
          {
            "address.city": "Milano"
          },
          {
            "address.city": "Roma"
          }
        ]
      }
  }
]
```

3. Clienti che **non** hanno il campo `phone`.

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        phone: {$exists: false}
      }
  }
]
```

4. Clienti con `tier` `gold` o `silver` e almeno un interesse: restituisci solo `name`, `tier` e `address.city`, senza `_id`.

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        $or: [
          {
            tier: "gold"
          },
          {
            tier: "silver"
          }
        ],
        interests: {
          $ne: []
        }
      }
  },
  {
    $project:
      /**
       * specifications: The fields to
       *   include or exclude.
       */
      {
        name: 1,
        tier: 1,
        "address.city": 1,
        _id: 0
      }
  }
]
```

5. Prodotti della categoria `elettronica` con prezzo inferiore a 100, ordinati per prezzo decrescente.

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        category: "elettronica",
        price: {
          $lt: 100
        }
      }
  },
  {
    $sort:
      /**
       * Provide any number of field/order pairs.
       */
      {
        price: -1
      }
  }
]
```

6. Prodotti che hanno il tag `offerta` e stock maggiore di 0.

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        tags: {
          $in: ["offerta"]
        },
        stock: {
          $gt: 0
        }
      }
  }
]
```

7. I 5 prodotti con rating più alto (a parità di rating, il più economico per primo).

```json
[
  {
    $sort:
      /**
       * Provide any number of field/order pairs.
       */
      {
        rating: -1,
        price: 1
      }
  },
  {
    $limit:
      /**
       * Provide the number of documents to limit.
       */
      5
  }
]
```

8. Terza pagina di prodotti ordinati per nome crescente, con pagine da 10 elementi (cioè i prodotti dal 21° al 30°).

```json
[
  {
    $sort:
      /**
       * Provide any number of field/order pairs.
       */
      {
        name: 1
      }
  },
  {
    $skip:
      /**
       * Provide the number of documents to skip.
       */
      20
  },
  {
    $limit:
      /**
       * Provide the number of documents to limit.
       */
      10
  }
]
```

9.  Ordini consegnati (`delivered`) pagati con `paypal` il cui totale è superiore a 300.

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        status: "delivered",
        paymentMethod: "paypal",
        total: {
          $gt: 300
        }
      }
  }
]
```

10. Ordini che contengono almeno una riga con `qty` maggiore o uguale a 3 (suggerimento: `$elemMatch` o dot notation).

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        items: {
          $elemMatch: {
            qty: {
              $gte: 3
            }
          }
        }
      }
  }
]
```


## Parte 2 – Aggregazioni (40 punti, 5 per esercizio)

Da svolgere in Compass (tab *Aggregations*). Riporta la pipeline completa in `risposte.md`.

1. Numero di ordini per `status`, ordinati dal più numeroso.

```json
[
  {
    $group:
      /**
       * _id: The id of the group.
       * fieldN: The first field name.
       */
      {
        _id: "$status",
        totale: {
          $sum: 1
        }
      }
  },
  {
    $sort:
      /**
       * Provide any number of field/order pairs.
       */
      {
        totale: -1
      }
  }
]
```

2. Per ogni categoria di prodotto: prezzo medio, prezzo massimo e numero di prodotti. Ordina per prezzo medio decrescente.

```json
[
  {
    $group:
      /**
       * _id: The id of the group.
       * fieldN: The first field name.
       */
      {
        _id: "$category",
        PrezzoMedio: {
          $avg: "$price"
        },
        PrezzoMassimo: {
          $max: "$price"
        },
        NumeroProdotti: {
          $sum: 1
        }
      }
  },
  {
    $sort:
      /**
       * Provide any number of field/order pairs.
       */
      {
        PrezzoMedio: -1
      }
  }
]
```

3. Per ogni mese del 2023 (campo `orderDate`): numero di ordini e incasso totale (`total`), esclusi gli ordini `cancelled`. Ordina per mese crescente.

```json
[
  {
    $match: {
      status: {
        $ne: "cancelled"
      },
      orderDate: {
        $gte: new Date("2023-01-01"),
        $lt: new Date("2024-01-01")
      }
    }
  },
  {
    $group: {
      _id: {
        $month: "$orderDate"
      },
      NumeroOrdini: {
        $sum: 1
      },
      IncassoTotale: {
        $sum: "$total"
      }
    }
  },
  {
    $sort: {
      _id: 1
    }
  }
]
```

4. I 5 clienti che hanno speso di più (somma di `total`, esclusi gli annullati). Il risultato deve contenere nome del cliente (non solo l'id), numero di ordini e totale speso.

```json
[
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        status: {
          $ne: "cancelled"
        }
      }
  },
  {
    $group:
      /**
       * _id: The id of the group.
       * fieldN: The first field name.
       */
      {
        _id: "$customerId",
        SommaTotale: {
          $sum: "$total"
        },
        NumeroOrdini: {
          $sum: 1
        }
      }
  },
  {
    $lookup:
      /**
       * from: The target collection.
       * localField: The local join field.
       * foreignField: The target join field.
       * as: The name for the results.
       * pipeline: Optional pipeline to run on the foreign collection.
       * let: Optional variables to use in the pipeline field stages.
       */
      {
        from: "customers",
        localField: "_id",
        foreignField: "_id",
        as: "result"
      }
  },
  {
    $project:
      /**
       * specifications: The fields to
       *   include or exclude.
       */
      {
        _id: 0,
        nome: {
          $first: "$result.name"
        },
        SommaTotale: 1,
        NumeroOrdini: 1
      }
  }
]
```

5. Per ogni ordine, aggiungi i dati del cliente tramite `$lookup`; restituisci solo `_id` dell'ordine, `total` e `name` e `address.city` del cliente. Mostra gli ordini la cui `shippingCity` è **diversa** dalla città di residenza del cliente.

```json
[
  {
    $lookup:
      /**
       * from: The target collection.
       * localField: The local join field.
       * foreignField: The target join field.
       * as: The name for the results.
       * pipeline: Optional pipeline to run on the foreign collection.
       * let: Optional variables to use in the pipeline field stages.
       */
      {
        from: "customers",
        localField: "customerId",
        foreignField: "_id",
        as: "result"
      }
  },
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        $expr: {
          $ne: ["$shippingCity", { $first: "$result.address.city" }]
        }
      }
  },
  {
    $project:
      /**
       * specifications: The fields to
       *   include or exclude.
       */
      {
        _id: 1,
        total: 1,
        nome: {
          $first: "$result.name"
        },
        address: {
          $first: "$result.address.city"
        }
      }
  }
]
```

6. I 5 prodotti più venduti in termini di quantità totale (`$unwind` su `items`, escludi gli ordini annullati), con nome del prodotto e quantità venduta.

```json
[
  {
    $match: {
      status: {
        $ne: "cancelled"
      }
    }
  },
  {
    $unwind: "$items"
  },
  {
    $group: {
      _id: "$items.productId",
      quantitaVenduta: {
        $sum: "$items.qty"
      }
    }
  },
  {
    $sort: {
      quantitaVenduta: -1
    }
  },
  {
    $limit: 5
  },
  {
    $lookup:
      /**
       * from: The target collection.
       * localField: The local join field.
       * foreignField: The target join field.
       * as: The name for the results.
       * pipeline: Optional pipeline to run on the foreign collection.
       * let: Optional variables to use in the pipeline field stages.
       */
      {
        from: "products",
        localField: "_id",
        foreignField: "_id",
        as: "result"
      }
  },
  {
    $project:
      /**
       * specifications: The fields to
       *   include or exclude.
       */
      {
        _id: 0,
        NomeProdotto: {
          $first: "$result.name"
        },
        quantitaVenduta: 1
      }
  }
]
```

7. Ricavo (qty × unitPrice) per categoria di prodotto, solo ordini `delivered`, ordinato per ricavo decrescente. (Servono `$unwind` + `$lookup` + `$group`.)

```json
[
  {
    $match: {
      status: "delivered"
    }
  },
  {
    $unwind: "$items"
  },
  {
    $lookup: {
      from: "products",
      localField: "items.productId",
      foreignField: "_id",
      as: "product"
    }
  },
  {
    $unwind: "$product"
  },
  {
    $group: {
      _id: "$product.category",
      ricavo: {
        $sum: {
          $multiply: ["$items.qty", "$items.unitPrice"]
        }
      }
    }
  },
  {
    $sort: {
      ricavo: -1
    }
  }
]
```

8. Per ogni tier di cliente: numero di clienti che hanno effettuato almeno un ordine e spesa media per cliente. (Suggerimento: raggruppa prima per cliente, poi per tier.)

```json
[
  {
    $group: {
      _id: "$customerId",
      spesaCliente: {
        $sum: "$total"
      }
    }
  },
  {
    $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "_id",
      as: "customer"
    }
  },
  {
    $unwind: "$customer"
  },
  {
    $group: {
      _id: "$customer.tier",
      numeroClienti: {
        $sum: 1
      },
      spesaMediaPerCliente: {
        $avg: "$spesaCliente"
      }
    }
  }
]
```
