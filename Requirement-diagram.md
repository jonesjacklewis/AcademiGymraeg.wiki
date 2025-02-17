    requirementDiagram

    functionalRequirement store nouns {
    id: 1
    text: store a list of nouns in both English and Welsh along with the gender.
    risk: high
    verifymethod: inspection
    }

    element system {
    type: simulation
    }

    system - satisfies -> store nouns
