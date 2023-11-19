# 游戏内属性 Game Attributes

## 玩家属性 Player Attributes
目前内置以下属性，这些属性的默认值在 `UDAttributeComponent` 中
```c++
AttackRange = 100;
Damage = 2.0f;
AbilityPower = 0.0f;
Mana = 0.0f;
Level = 1;
CurrentLevelXP = 0.0f;
Armour = 0;
KnockBackResistance = 1;
CriticalChance = 0;
CriticalDamageEnhance = 0;
AttackSpeedEnhance = 100.0f;
```
其中可以注意的是 `CriticalDamageEnhance` 和 `AttackSpeedEnhance`, 属性带 `Enchance` 的为加法乘区, 玩家默认 `AttackSpeedEnhance` 为 `100.f`, 若武器 `AttackSpeedEnhance` 为 `60.f` 则最终结算到玩家持有此装备在主手并且进行攻击时的攻击速度为 `100.f + 60.f = 160.f` ,这个数值在实际的动画和攻击频率为每秒 `160.f / 100.0f = 1.6f` 次。
故最终攻速 
```
AttackSpeed = AttackSpeedEnhance / 100.0f
```
同理, 如果一个装备例如重武器被玩家持有在主手, 则重武器的 `AttackSpeedEnhance` (通常为负数) 与玩家属性的 `AttackSpeedEnhance` 相加通常降低玩家原本的攻速,但是最低值不会低于 0。
## 装备属性 Equipment Attributes
装备所有属性将会由一个 struct 进行封装, 如果该装备不包含其属性则默认值为 0。
```c++
USTRUCT(BlueprintType)
struct FEquipmentAttribute : public FTableRowBase
{
	GENERATED_BODY()
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Damage")
	int32 Damage;
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="MagicDamage")
	int32 MagicDamage;
	UPROPERTY(BlueprintReadWrite, EditAnywhere, meta=(DisplayName="Speed", MakeStructureDefaultValue= 0.0f))
	float AttackSpeed;
	UPROPERTY(BlueprintReadWrite, EditAnywhere, meta=(DisplayName="Durability", MakeStructureDefaultValue= 0))
	int32 Durability;
	UPROPERTY(BlueprintReadWrite, EditAnywhere, meta=(DisplayName="CriticalChance", MakeStructureDefaultValue= 0))
	int32 CriticalChance;
	UPROPERTY(BlueprintReadWrite, EditAnywhere, meta=(DisplayName="CriticalDamage", MakeStructureDefaultValue= 0))
	int32 CriticalDamage;
};
```
随着项目进度,会有更多的属性
# 属性乘区 Attribute Multiplier
### 攻击频率计算 Attack Speed Calculation
``` c++
AttackSpeed(final) = (AttackSpeedEnhance(player) + AttackSpeedEnhance(equipment)) * AttackSpeedEnhance(buff) / 100.0f
```
- AttackSpeedEnhance(player) 为 float 值, 最低为 0
- AttackSpeedEnhance(equipment) 为 float 值, 最低为 0
- AttackSpeedEnhance(buff) 为 float 值, 最低大于 0
- **AttackSpeed(final) 为 float 值, 最低为 0**
### 暴击率与爆伤计算 Critic Chance and Damage Calculation
**暴击率 Critic Chance**
``` c++
CriticalChance(final) = CriticalChance(player) + CriticalChance(equipment) + CriticalChance(buff) / 100.0f
```
- CriticalChance(player) 为 float 值, 最低为 0
- CriticalChance(equipment) 为 float 值, 最低为 0
- CriticalChance(buff) 为 float 值, 最低为 0
- **CriticalChance(final) 为 float 值, 最低为 0, 最高为 100**

**爆伤 Critic Damage**
``` c++
CriticalDamage(final) = CriticalDamageEnhance(player) + CriticalDamageEnhance(equipment) + CriticalDamageEnhance(buff) - CriticalDamageDefenseEnhance(target)/ 100.0f
```
- CriticalDamageEnhance(player) 为 float 值, 最低为 0
- CriticalDamageEnhance(equipment) 为 float 值, 最低为 0
- CriticalDamageEnhance(buff) 为 float 值, 最低为 0
- CriticalDamageDefenseEnhance(target) 为 float 值, 最低为 0
- **CriticalDamage(final) 为 float 值, 最低为 1**

### 防御计算 Defence Calculation
**护甲乘区**
``` c++
Armour(final) = Armour(player) + Armour(equipment) + Armour(buff)
```
- Armour(player) 为 int 值, 最低为 0
- Armour(equipment) 为 int 值, 最低为 0
- Armour(buff) 为 int 值, 最低为 0
- **Armour(final) 为 int 值, 最低为 0**
**伤害减免**
```c++
DamageReducePhysicalDamage(final) = 100/(100 + Armour(final))
```

**魔抗乘区**
``` c++
MagicDefense(final) = MagicDefense(player) + MagicDefense(equipment) + MagicDefense(buff)
```
- MagicDefense(player) 为 int 值, 最低为 0
- MagicDefense(equipment) 为 int 值, 最低为 0
- MagicDefense(buff) 为 int 值, 最低为 0
- **MagicDefense(final) 为 int 值, 最低为 0**
**伤害减免**
```c++
DamageReduceMagicalDamage(final) = 100/(100 + MagicDefense(final))
```

### 伤害计算 Damage Calculation
伤害包含的属性被封装到 FHitData 中, 该数据传递给目标的 AttributeComponent 进行进一步处理。
```c++
USTRUCT(BlueprintType)
struct FHitData : public FTableRowBase
{
	GENERATED_BODY()
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Damage")
	float Damage;
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="MagicDamage")
	float MagicDamage;
	UPROPERTY(BlueprintReadWrite, EditAnywhere, meta=(DisplayName="IsCritic", MakeStructureDefaultValue= true))
	bool IsCritic;
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="CriticalDamage")
	int32 CriticalDamage;
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Instigator")
	APawn* InstigatorPawn;
};
```
**实际伤害**
```c++
ApplyDamage(final) = CriticalDamage * Damage * DamageReduce
```