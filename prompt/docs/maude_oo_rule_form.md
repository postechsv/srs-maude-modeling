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
