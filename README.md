# Continia Document Output and Delivery Network – C/SIDE (BC14) for Germany

This repository holds C/SIDE objects of **Continia Document Output 25** and **Continia Delivery Network 25** for **Business Central 14 (C/SIDE)**, plus the changes needed for the German e-invoicing mandate.

> [!IMPORTANT]
> C/SIDE versions are **out of support** under the [Continia software lifecycle and scope of support](https://docs.continia.com/en-us/continia-document-capture/development-and-administration/software-lifecycle-and-scope-of-support/).
> This code is published **as-is, without warranty and without support**, to help partners and customers who are still on BC14 meet the German e-invoicing requirements. Applying it to a database is the responsibility of the partner or customer.

## How the repository is organised

The history is built so every change is visible as a diff:

1. **Base**: the Document Output 25 and Delivery Network 25 objects for BC14, exactly as shipped.
2. **Changes**: the German e-invoicing changes, as commits on top of the base.

To see what changed, open the commit history or compare two commits on GitHub.

| Folder | Product | Object IDs |
|---|---|---|
| `DocumentOutput/` | Continia Document Output 25 | 6175xxx, MenuSuite 1053 |
| `DeliveryNetwork/` | Continia Delivery Network 25 | 6086xxx, 6225xxx, 6252xxx, MenuSuite 1054 |
| `StandardModifications/` | Business Central 14 standard objects that the changes add fields to | Table 325, page 472 |

Each object is one C/SIDE text export (`.TXT`), named by type and ID, for example `COD6175271.TXT`.

## Prerequisites

- Business Central 14 on C/SIDE.
- Continia Document Output 25 and Continia Delivery Network 25 installed.

The objects are based on Business Central 14 with Document Output 25 and Delivery Network 25. On other NAV, Document Output or Delivery Network versions, it is up to the partner to work out how to merge the changes into their own solution.

## Applying the changes

1. Back up the database.
2. Compare the changed objects with the objects in your database, especially if they contain your own modifications.
3. Merge or import the objects in the C/SIDE Object Designer and compile them.
4. Test in a non-production environment before going live.

The files are C/SIDE exports in the OEM code page, with CRLF line endings, so special characters may look wrong in the GitHub web view. Import them as they are; don't re-save them in another encoding.

## Contributions

This repository is read-only for the public. Issues and contributions from outside Continia are not accepted.
