
# 🥇 My first feature

The first slice of my backlog's most valuable feature: listings, offered or asked for, that anyone can take.

## 📋 My listings

```csv
id,side,what,description,when,price,unit,by,taken_by
m1,offer,Early run buddy,An easy 5 km around the lake at a chatty pace,Mon 06:00,2,energy,Taylor,
m2,request,Basketball workout buddy,Looking for someone to play basketball with after class,Tue 17:00,2,energy,Jackson,
m3,offer,Gym day pass,One guest pass to the campus gym,Sat 10:00,6,dollars,Riley,
m4,request,Gym day pass,A guest pass for a visiting cousin,Sat 10:00,4,dollars,Sam,
m5,offer,Stretch class,Twenty minutes of stretches after the lunch swim,Wed 12:45,20,minutes,Casey,
m6,request,Swim technique tips,Watch my crawl and name one thing to fix,Thu 12:15,1,knowledge,Morgan,
```
{: .dataset #listing }

[My listings](#)
{: .datagrid source="listing" #my_list columns="what, side, when, price, unit, by, taken_by" height="230" }

[One listing](#)
{: .form master="my_list" #one_listing editable="true" title="📝 One listing — pick it in the list" }

[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }

## 🧪 My proof

```gherkin
Feature: My first feature
  Scenario: I display the list
    When I display the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::
    Then I see its listings
    :::python
    assert self.list.row_count > 0, "your list is empty — ask Bill for your listings, page 2"
    :::

  Scenario: I take one
    Given an open listing, picked in the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    takers: list = [str(t or "").strip() for t in self.list.source.values("taken_by")]
    assert takers, "your list is empty — ask Bill for your listings, page 2"
    assert "" in takers, "every listing is taken already"
    self.list.select(takers.index("") + 1)
    :::
    When I take it
    :::python
    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button yet — page 3"
    take.click()
    :::
    Then it is taken
    :::python
    assert str(self.list.row.taken_by or "").strip(), "the listing is still open — your button wrote no name (signed in?)"
    :::
```
{: .feature #feature_01 visible="true" status="pending" }
