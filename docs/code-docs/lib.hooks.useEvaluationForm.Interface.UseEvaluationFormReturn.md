[frontend](../wiki/packages) / [lib/hooks/useEvaluationForm](../wiki/lib.hooks.useEvaluationForm) / UseEvaluationFormReturn

# Interface: UseEvaluationFormReturn

Defined in: [lib/hooks/useEvaluationForm.ts:44](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L44)

The return type of the useEvaluationForm hook.

## Properties

### errorMessage

> **errorMessage**: `string`

Defined in: [lib/hooks/useEvaluationForm.ts:48](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L48)

***

### isLoading

> **isLoading**: `boolean`

Defined in: [lib/hooks/useEvaluationForm.ts:46](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L46)

***

### resetStatus()

> **resetStatus**: () => `void`

Defined in: [lib/hooks/useEvaluationForm.ts:53](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L53)

#### Returns

`void`

***

### save()

> **save**: () => `Promise`\<`void`\>

Defined in: [lib/hooks/useEvaluationForm.ts:52](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L52)

#### Returns

`Promise`\<`void`\>

***

### saveStatus

> **saveStatus**: [`SaveStatusType`](../wiki/components.molecules.saveStatus.saveStatus.TypeAlias.SaveStatusType)

Defined in: [lib/hooks/useEvaluationForm.ts:47](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L47)

***

### setFieldValue()

> **setFieldValue**: (`field`, `value`) => `void`

Defined in: [lib/hooks/useEvaluationForm.ts:50](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L50)

#### Parameters

##### field

`"informationAccuracy"` | `"responseHelpfulness"` | `"responseRelevance"` | `"responseCompleteness"` | `"conversationalQuality"` | `"overallSatisfaction"`

##### value

`number`

#### Returns

`void`

***

### validate()

> **validate**: () => `boolean`

Defined in: [lib/hooks/useEvaluationForm.ts:51](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L51)

#### Returns

`boolean`

***

### validationErrors

> **validationErrors**: `Record`\<`string`, `string`\>

Defined in: [lib/hooks/useEvaluationForm.ts:49](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L49)

***

### values

> **values**: [`DrizzleHumanEvaluationUpdateMetrics`](../wiki/lib.db.types.TypeAlias.DrizzleHumanEvaluationUpdateMetrics)

Defined in: [lib/hooks/useEvaluationForm.ts:45](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useEvaluationForm.ts#L45)
