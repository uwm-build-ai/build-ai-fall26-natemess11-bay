# 🛒 My market

Everyone's listings, in one place: offers and requests, open until someone takes them.

[The marketplace](_marketplace.md)
{: .import }

[The class market](#)
{: .datagrid source="Listing" #listings columns="what, side, when, price, unit, by, taken_by, stage" height="260" }

[One listing](#)
{: .form master="listings" #listing_form title="🏷️ One listing — pick it in the list" }

{= listings.row.description }

```csv
name,lat,lng
UWM Lubar Hall,43.0766,-87.8815
```
{: .map zoom="14" height="280" }

```csv
Name,Value
A,3
B,5
C,2
```
{: .chart type="bar" x="Name" y="Value" height="240" title="Values" }

```yaml
name: Camille
role: buyer
```
{: .form }

[💼 My wallet](#)
{: .chart source="Wallet" type="bar" x="unit" y="amount" height="200" #wallet }
