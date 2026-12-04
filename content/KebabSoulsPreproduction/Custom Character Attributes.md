## Attribute set - Overview
The custom character attributes is a core of GAS, allowing me to create a custom set of attributes that are needed for all the functionality of the rest of my systems. These attributes allow me to also define the core stats the player will need within the game such as Health, Stamina, Armour etc. Where these differ from variables is that they allow me to be more efficient and lightweight, these exist outside of the core player blueprint and therefore very little hard referencing is required in order to modify them.  

The attributes I am defining on the player are


| Attribute      | Definition                                                                                                                                                                                                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MaxHealth      | The hard maximum amount of health the player has. Can only be modified through specific interactions such as levelling up or certain debuffs. Cannot go below a value of 1 but no current cap on how high it can go.                                                                      |
| MaxStamina     | The hard maximum amount of stamina the player has. Can only be modified through specific interactions such as levelling up or certain debuffs. Cannot go below a value of 1 but no current cap on how high it can go.                                                                     |
| CurrentHealth  | How much health the player currently has, if its reduced to 0 then the player dies. Actively modified through play and actions such as taking damage or drinking a health potion will decrease it or increase it respectively.                                                            |
| CurrentStamina | How much stamina the player currently has, if its reduced to 0 then the player will not be able to take any actions. Actively modified through play and actions such as dodge rolling, attacking or jumping. Stamina passively regenerates after a short period of not using any actions. |
| Armour         | How much defence the player has. This is modified through equipping various items and armour to increase the stat and represents a flat damage reduction from incoming damage. Further explained in [[Advanced Damage System]]                                                            |

These attributes built the core of how the player interacts with the other systems I'm building as well as giving me a giving me a strong foundational approach to building the rest of the systems as everything is essentially built off of this ability system component whether it's interacting with the player or the enemy.

Learning how to implement the attributes that was the first experience into C++ that I had with this project and therefore it was quite slow to begin with taking me around half a week to a week to implement properly as long as using sorting out any debug in the code. Once the base attributes of Max health and Max stamina etc were set up however implementing further attributes further expand and build upon systems would become significantly easier as the process is the same for all of the attributes it would just need scaling up.

## Ability system component

Another advantage of creating the attribute set is that it allowed me to create a custom component on the player character called the Ability System component this would allow me to directly access the specific attributes the player had as well as a greater level of control over modifying these attributes. This can be seen in the way that I calculate and apply damage as well as the way that I apply the [[Dodge Rolling]] ability in other blueprints to the player through GAS.
![[Default armour PNG.png]]
Here you can see an example of me using the ability system component from the player to customise specifically the attributes that are on that player in this example it's used to set a default value for the armour.


## Attribute Set - Implementation
```
public:
	//Constructor
	UKebabSoulsAttributes();
	
	// Current Stamina
	UPROPERTY(BlueprintReadOnly, Category = "Stamina", ReplicatedUsing = OnRep_CurrentStamina)
	FGameplayAttributeData CurrentStamina;
	ATTRIBUTE_ACCESSORS(UKebabSoulsAttributes, CurrentStamina)

	// Maximum Stamina
	UPROPERTY(BlueprintReadOnly, Category = "Stamina", ReplicatedUsing = OnRep_MaxStamina)
	FGameplayAttributeData MaxStamina;
	ATTRIBUTE_ACCESSORS(UKebabSoulsAttributes, MaxStamina)

```

In the code snippet above you can see how I define the attributes in their header file. Note that all other attributes are created and defined this way this is just an example snippet. The actual default values of the attributes themselves are defined in the CPP file. These are only set to avoid null reference exception errors though as they are modified during runtime specifically during the initialisation of the player. You can see in the code snippet below how they are defined.
```
UKebabSoulsAttributes::UKebabSoulsAttributes()
	: CurrentHealth(100.f), MaxHealth(150.f), CurrentStamina(100.f), MaxStamina(100.f), AttackPower(0.f), TotalArmour(0.f), IncomingDamage(0.f)
```

Another key note is that the attributes have pre attribute changed and post attribute changed executions that allow you to modify how the attributes actually interact within themselves before any changes are applied during runtime within my project I use this to clamp the values of the current health and current stamina to ensure that they never go above their maximum or below zero.

```
 void UKebabSoulsAttributes::PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue)
 {
     Super::PreAttributeChange(Attribute, NewValue);

     // If maximums change, scale current to keep the same percentage
     if (Attribute == GetMaxHealthAttribute())
     {
         const float OldMax = MaxHealth.GetCurrentValue();
         const float NewMax = NewValue;
         if (!FMath::IsNearlyZero(OldMax) && !FMath::IsNearlyEqual(OldMax, NewMax))
         {
             const float CurrentHealthPct = CurrentHealth.GetCurrentValue() / OldMax;
             CurrentHealth.SetCurrentValue(FMath::Clamp(CurrentHealthPct * NewMax, 0.f, NewMax));
         }
     }
     else if (Attribute == GetMaxStaminaAttribute())
     {
         const float OldMax = MaxStamina.GetCurrentValue();
         const float NewMax = NewValue;
         if (!FMath::IsNearlyZero(OldMax) && !FMath::IsNearlyEqual(OldMax, NewMax))
         {
             const float CurrentStaminaPct = CurrentStamina.GetCurrentValue() / OldMax;
             CurrentStamina.SetCurrentValue(FMath::Clamp(CurrentStaminaPct * NewMax, 0.f, NewMax));
         }
     }

     // Clamp direct changes to current values so they never go below 0 or above their max
     if (Attribute == GetCurrentHealthAttribute())
     {
         const float Upper = FMath::Max(MaxHealth.GetCurrentValue(), 0.f);
         NewValue = FMath::Clamp(NewValue, 0.f, Upper);
     }
     else if (Attribute == GetCurrentStaminaAttribute())
     {
         const float Upper = FMath::Max(MaxStamina.GetCurrentValue(), 0.f);
         NewValue = FMath::Clamp(NewValue, 0.f, Upper);
     }
 }
 void UKebabSoulsAttributes::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
 {
     Super::PostGameplayEffectExecute(Data);

     // Clamp after effects have executed to ensure values remain valid
     if (Data.EvaluatedData.Attribute == GetCurrentHealthAttribute())
     {
         const float Upper = FMath::Max(MaxHealth.GetCurrentValue(), 0.f);
         CurrentHealth.SetCurrentValue(FMath::Clamp(CurrentHealth.GetCurrentValue(), 0.f, Upper));
     }

     if (Data.EvaluatedData.Attribute == GetCurrentStaminaAttribute())
     {
         const float Upper = FMath::Max(MaxStamina.GetCurrentValue(), 0.f);
         CurrentStamina.SetCurrentValue(FMath::Clamp(CurrentStamina.GetCurrentValue(), 0.f, Upper));
     }
```

This attribute set is then initialised along with the ability system component in the player's header file at the start of runtime.

```
	//Ability System Component
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Abilities", meta = (AllowPrivateAccess = "true"))
	UAbilitySystemComponent* AbilitySystemComponent;

	//KebabSoulsAttributeSet Attribute Set
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Abilities", meta = (AllowPrivateAccess = "true"))
	UKebabSoulsAttributes* AttributeSet;

	//Initalise Attributes
	void InitiliseAttributes();
```
