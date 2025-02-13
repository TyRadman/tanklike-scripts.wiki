# Tanklike – Codebase Overview

This document provides an organized overview of all scripts in **Tanklike**, categorized based on **functionality and depth**.

---

## **1. Core Gameplay Systems**
### **1.1. Unit Controllers**
#### **1.1.1. Player**
- `PlayerController.cs`
- `PlayerMovement.cs`
- `PlayerShooter.cs`
- `PlayerCrosshairController.cs`
- `PlayerSuperAbilities.cs`
- `PlayerHealth.cs`
- `PlayerFuel.cs`
- `PlayerStatsController.cs`
- `PlayerUpgrades.cs`
- `PlayerSkillsController.cs`
- `PlayerInventoryController.cs`
- `PlayerJump.cs`
- `PlayerOverHeat.cs`
- `PlayerShield.cs`
- `PlayerTurretController.cs`
- `PlayerVisualEffects.cs`
- `PlayerWeaponSwapper.cs`
- `PlayerTools.cs`
- `PlayerConfirmPanelController.cs`
- `PlayerCoinsManager.cs`
- `PlayerConstraintsManager.cs`
- `PlayerDetector.cs`
- `PlayerDropsCollector.cs`
- `PlayerEnergy.cs`
- `PlayerExperience.cs`
- `PlayerHUDAnimation.cs`
- `PlayerInGameUIController.cs`
- `PlayerInputHandler.cs`
- `PlayerInteractions.cs`
- `PlayerNotificationController.cs`
- `PlayerPredictedPosition.cs`
- `PlayerProfile.cs`
- `PlayerSkin.cs`
- `PlayerSpawner.cs`
- `PlayerStatsModifiersDisplayer.cs`
- `PlayerTempInfoSaver.cs`
- `PlayerType.cs`

#### **1.1.2. Enemy**
- `EnemyAIController.cs`
- `EnemyBTController.cs`
- `EnemyMovementAI.cs`
- `EnemyShooter.cs`
- `EnemyHealth.cs`
- `EnemyStateType.cs`
- `EnemyTurretAI.cs`
- `EnemyTurretController.cs`
- `EnemyDifficultyModifier.cs`
- `EnemyEffects.cs`
- `EnemyItemDropper.cs`
- `EnemyVisualEffects.cs`
- `EnemiesManager.cs`
- `EnemiesCombatManager.cs`
- `EnemiesDatabase.cs`
- `EnemiesDatabaseEditor.cs`

#### **1.1.3. Boss**
- `BossAIController.cs`
- `BossState.cs`
- `BossMovementController.cs`
- `BossHealth.cs`
- `BossAttackController.cs`
- `BossStateType.cs`
- `ThreeCannonBossMoveState.cs`
- `ThreeCannonBossAttackState.cs`
- `ThreeCannonBossIdleState.cs`
- `ThreeCannonBossDeathState.cs`
- `ThreeCannonBossIntroductionState.cs`
- `ThreeCannonBossSideMachineGunsAttackState.cs`
- `ThreeCannonBossMachineGunAttackState.cs`
- `ThreeCannonBossRocketLauncherState.cs`
- `ThreeCannonBossGroundPoundState.cs`
- `BossesManager.cs`
- `BossKeysManager.cs`
- `BossesDatabase.cs`
- `BossesDatabaseEditor.cs`
- `BossAttackState.cs`
- `BossDeathState.cs`
- `BossIdleState.cs`
- `BossIntroductionState.cs`
- `BossMoveState.cs`
- `BossHealthDifficultyModifier.cs`
- `ThreeCannonBossDifficultyModifier.cs`

---

## **2. AI & Behavior Trees**
### **2.1. Behavior Tree Core**
- `BehaviorTree.cs`
- `BehaviorTreeRunner.cs`
- `BehaviorTreeSettings.cs`
- `BehaviorTreeSearchDirectories.cs`
- `BTHelper.cs`
- `InterruptionMode.cs`
- `LoopMode.cs`
- `TimeMode.cs`

### **2.2. Behavior Tree Nodes**
#### **2.2.1. Action Nodes**
- `ActionNode.cs`
- `EmptyActionNode.cs`
- `PrintNode.cs`
- `RandomWaitNode.cs`
- `WaitNode.cs`

#### **2.2.2. Composite Nodes**
- `CompositeNode.cs`
- `ParallelNode.cs`
- `RandomSelectorNode.cs`
- `RandomSequenceNode.cs`
- `SelectorNode.cs`
- `SequenceNode.cs`

#### **2.2.3. Decorator Nodes**
- `DecoratorNode.cs`
- `ConditionalLoopNode.cs`
- `LoopNode.cs`
- `CooldownNode.cs`
- `FailureNode.cs`
- `ForceStateNode.cs`
- `InvertNode.cs`
- `RepeatNode.cs`
- `SucceederNode.cs`
- `TimeoutNode.cs`

#### **2.2.4. Other Nodes**
- `RootNode.cs`
- `NodeState.cs`
- `BehaviorTreeNode.cs`
- `ConditionalCheckNode.cs`

### **2.3. Behavior Tree Editor**
- `BehaviorTreeEditor.cs`
- `BehaviorTreeSearchDirectories_Editor.cs`
- `BehaviorTreeView.cs`
- `InspectorView.cs`
- `NodeScriptGenerator.cs`
- `NodeSearchWindowProvider.cs`
- `SplitView.cs`
- `ToolBarMenuView.cs`
- `CustomBlackboard.cs`

### **2.4. Behavior Tree Node Views**
- `ActionNodeView.cs`
- `CompositeNodeView.cs`
- `DecorateNodeView.cs`
- `NodeView.cs`
- `RootNodeView.cs`
- `NodeViewPort.cs`

---

## **3. Weapons & Projectiles**
### **3.1. Core Weapon System**
- `Weapon.cs`
- `AOEWeapon.cs`
- `LaserWeapon.cs`
- `NormalShot.cs`
- `Rocket.cs`
- `LaserGun.cs`
- `ShotGun.cs`
- `MachineGun.cs`
- `SuperShot.cs`
- `BazookaWeaponUpgrade.cs`
- `BaseWeaponUpgrade.cs`

### **3.2. Projectile Mechanics**
- `Projectile.cs`
- `Bullet.cs`
- `BulletData.cs`
- `PiercingImpact.cs`
- `ProjectileImpactSpawnProjectiles.cs`
- `SpeedOverDeflections.cs`
- `ChangingValueSpeedOverLife.cs`
- `SpeedOverLife.cs`
- `ExplosiveHealth.cs`
- `ExplosiveShooter.cs`
- `Crate.cs`
- `DestructableTag.cs`
- `DestructibleDropper.cs`
- `DestructibleWall.cs`
- `ExplosiveBarrel.cs`
- `IBoostDestructible.cs`
- `IDropper.cs`
- `Stone.cs`

---

## **4. Skills, Abilities & Upgrades**
### **4.1. Core Ability System**
- `Ability.cs`
- `BoostAbilityHolder.cs`
- `SuperAbilityHolder.cs`
- `Skill.cs`
- `SkillHolder.cs`
- `SkillUpgrade.cs`
- `AbilityUpgrades.cs`
- `WeaponUpgrades.cs`
- `StatUpgrade.cs`
- `UpgradeMainInfo.cs`
- `AutoHPRefillUpgrade.cs`
- `MaxHPUpgrade.cs`

### **4.2. Special Abilities**
- `ExplosiveTeleportationAbility.cs`
- `ExplosiveTeleportationAbilityUpgrades.cs`
- `FireTrail.cs`
- `FireTrailSpot.cs`
- `HoldAbilityHolder.cs`
- `E_BoostAbilityType.cs`
- `EmptyAbility.cs`
- `NewSkillUpgrade.cs`
- `SuperAbilityHolderUpgrade.cs`
- `UnlockChargeAttackUpgrade.cs`
- `UnlockSuperAbilityUpgrade.cs`
- `SpeedBoostOnMaxFuelUpgrade.cs`

---


