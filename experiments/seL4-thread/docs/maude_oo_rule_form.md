A typical configuration will have the form

    ⟨Ob-1⟩ ... ⟨Ob-k⟩ ⟨Mes-1⟩ ... ⟨Mes-n⟩

where ⟨Ob-1⟩, ..., ⟨Ob-k⟩ are objects, ⟨Mes-1⟩, ..., ⟨Mes-n⟩ are messages, and the order is immaterial.
An important consideration about object systems is that object names must be unique. More precisely there should not be two objects with the same identifier in the same configuration. There might be repeated identifiers in nested configurations, or in separate configurations, but not in the same configuration. This property is key for message delivery.

In general, a rewrite rule for an object system has the form

    rl ⟨Ob-1⟩ ... ⟨Ob-k⟩ ⟨Mes-1⟩ ... ⟨Mes-n⟩
      => ⟨Ob'-1⟩ ... ⟨Ob'-j⟩ ⟨Ob-k+1⟩ ... ⟨Ob-m⟩ ⟨Mes'-1⟩ ... ⟨Mes'-p⟩ .

where ⟨Ob'-1⟩, ..., ⟨Ob'-j⟩ are updated versions of ⟨Ob-1⟩, ..., ⟨Ob-j⟩ for j ≤ k, ⟨Ob-k+1⟩, ..., ⟨Ob-m⟩ are newly created objects, and ⟨Mes'-1⟩, ..., ⟨Mes'-p⟩ are new messages. An important special case are rules with a single object and at most one message on the lefthand side. These are called asynchronous rules. They directly model asynchronous distributed interactions. Rules involving multiple objects are called synchronous; they are used to model higher-level communication abstractions.
The operation getClass takes an object as argument and returns its actual class. See examples below. This operation will be particularly useful when combined with the inheritance relation (e.g., see the use of the getClass operation in the example in Section 7.6).

---

# Additional Rules
These rules are not part of the Maude manual. Follow them when writing the model.

1. In an object pattern in a rule or an equation, write only the attributes that the statement reads or changes. Maude adds the remaining attributes automatically.
2. Do not write a variable for the remaining attributes, and do not use the dnt attribute.
3. Two object patterns in one rule always match two different objects, because object names are unique. A rule whose condition requires two of its objects to have the same name never applies. Do not write such a rule.
4. Object names are built from identities. For each class, declare one Oid constructor whose name is the class name with a lowercase first letter and whose arguments are the values of the class's identity attributes, in order; a class whose identity is [] gets a constant. The identity attributes are carried in the name and are not declared as attributes of the class. An object of another class that refers to an object holds its name in an attribute of sort Oid (a set of names when it refers to several).

       class Item | blocked : Bool, usedKeys : NatSet, entries : OidSet .   --- identity [code]
       class Entry | target : Oid .                                         --- identity [item, key]
       op item : String -> Oid [ctor] .
       op entry : Oid Nat -> Oid [ctor] .

5. A rule reaches an object that is not named in its message through a name held in an attribute of another object in the rule, or through a name built with the constructors of Rule 4 from values already matched.

       crl [RULE-07] :
          addEntry(item(code), target, key)
          < item(code) : Item | blocked : false, usedKeys : keys, entries : itemEntries >
       =>
          < item(code) : Item | usedKeys : (key ; keys), entries : (entry(item(code), key) ; itemEntries) >
          < entry(item(code), key) : Entry | target : target >
          if not (key in keys) .

6. A message sent to every name in a set is written as one auxiliary message that carries the set. Declare it with msg, so that it is a message, and define it with two equations that turn it into one message per name. The equations only distribute the message; they read no object.

       msg itemRemoved : Oid Oid -> Msg .                      --- declared notice: receiver, removed item
       msg itemRemovedToEach : OidSet Oid -> Msg .             --- auxiliary
       eq itemRemovedToEach(noOids, removedItem) = none .
       eq itemRemovedToEach((holder ; holders), removedItem)
        = itemRemoved(holder, removedItem) itemRemovedToEach(holders, removedItem) .

       rl [RULE-05] :
          removeItem(removedItem)
          < removedItem : Item | entries : itemEntries >
       =>
          itemRemovedToEach(itemEntries, removedItem) .

7. A request that only reads every object of some classes is answered by an equation on a whole-state operator {_} : Configuration -> State, which replaces the request with its reply. {_} is used only in such equations, never in a rule, and for nothing else.

       eq { listItems(key) everything }
        = { itemList(key, itemViews(key, everything)) everything } .
