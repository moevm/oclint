SET(LIST_OF_RULES
    MallocSizeof
    StringCompare
    TooLongIfSequence
    GlobalVariable
    OnlyMainFunction
    TooComplexCondition
    )

BUILD_DYNAMIC_RULES("${LIST_OF_RULES}")
