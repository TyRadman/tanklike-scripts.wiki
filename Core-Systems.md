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

### **2.4 Behavior Tree Blackboard**
- `BlackboardKey.cs`
- `BlackboardVariablesContainer.cs`
- `ExposedBoolDisplay.cs`
- `ExposedColorDisplay.cs`
- `ExposedFloatDisplay.cs`
- `ExposedGameObjectDisplay.cs`
- `ExposedIntDisplay.cs`
- `ExposedScriptableObjectDisplay.cs`
- `ExposedStringDisplay.cs`
- `ExposedVariableDisplay.cs`
- `ExposedVector2Display.cs`
- `ExposedVector3Display.cs`
- `BoolExposedProperty.cs`
- `ColorExposedProperty.cs`
- `ExposedProperty.cs`
- `FloatExposedProperty.cs`
- `GameObjectExposedProperty.cs`
- `IntExposedProperty.cs`
- `ScriptableObjectExposedProperty.cs`
- `StringExposedProperty.cs`
- `Vector2ExposedProperty.cs`
- `Vector3ExposedProperty.cs`

### **2.5. Behavior Tree Node Views**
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

---

## **5. Procedural Level Generation**
### **5.1. Core Level System**
- `LevelGenerator.cs`
- `LevelData.cs`
- `GameplayRoomGenerator.cs`
- `RoomsBuilder.cs`
- `WaveData.cs`
- `LevelType.cs`
- `WallTile.cs`
- `GroundTile.cs`

### **5.2. Map Maker & Tools**
- `MapMaker.cs`
- `MapMakerBrushSizeButton.cs`
- `MapMakerCameraControl.cs`
- `MapMakerDimensionsTextBox.cs`
- `MapMakerManager.cs`
- `MapMakerMirrorButton.cs`
- `MapMakerMirroringController.cs`
- `MapMakerRoomGenerator.cs`
- `MapMakerSelector.cs`
- `MapMakerUI.cs`
- `MapSaver.cs`
- `MapTileStyler.cs`
- `MapTiles_SO.cs`
- `TileData.cs`
- `TileData_Gate.cs`
- `TileData_New.cs`
- `TileParent.cs`
- `GressArranger.cs`
- `MapMakerGateArranger.cs`
- `MapMakerSpawnPointArranger.cs`
- `MapMakerWallArranger.cs`
- `OverlaysArranger.cs`
- `TilesArranger.cs`
- `GrassProp.cs`
- `BaseTilesPainter.cs`
- `DestructibleWallsPainter.cs`
- `DroppersPainter.cs`
- `EnemiesPainter.cs`
- `ExplosivesPainter.cs`
- `GrassPainter.cs`
- `RoomPainter.cs`
- `MapEditorDisplayColors.cs`

---

## **6. UI & HUD Systems**
### **6.1. Core UI System**
- `HUDController.cs`
- `HealthBar.cs`
- `JumpBar.cs`
- `CrossHairVisuals.cs`
- `MinimapManager.cs`
- `PauseMenuManager.cs`
- `MainMenuUIController.cs`
- `PlayerHUD.cs`
- `PlayerStatsModifiersDisplayer.cs`
- `StatIconReference.cs`
- `PlayerNotificationController.cs`
- `HUDSkillIcon.cs`
- `SlantedBar.cs`
- `SegmentedBar.cs`
- `DamageScreenUIController.cs`
- `ResizableBar.cs`
- `SlantedHealthBar.cs`

### **6.2. Menu & Interaction**
- `ConfirmPanel.cs`
- `EffectsUIController.cs`
- `FadeUIController.cs`
- `SkillTreesManager.cs`
- `SkillsConnectedCell.cs`
- `SkillTreeAdditionalCellsGenerator.cs`
- `SkillTreeBranchBuilder.cs`
- `SkillTreeInfoDisplayer.cs`
- `SkillTreeUpgradeCell.cs`
- `SkillTreeUIDisplayer.cs`
- `SkillTreeViewModel.cs`
- `SkillTreeRandomSkillMenuController.cs`
- `SkillTreeUpgradesController.cs`
- `SkillTreePrefab.cs`
- `SkillTreeHolder.cs`
- `SkillTreeHolderEditor.cs`
- `SkillTreeLine.cs`
- `SkillTreeLinePreset.cs`
- `SkillTreeCell.cs`
- `SkillTreeCellPreset.cs`
- `SkillTreeCellEditor.cs`
- `SwappableCell.cs`
- `SwappableSkillsSelector.cs`
- `SwappablesNavigatable.cs`
- `UICell.cs`
- `ICell.cs`
- `SkillHolderCell.cs`
- `SkillOptionCell.cs`
- `WorkshopToolsNavigatable.cs`
- `WorkshopToolHolder.cs`
- `WorkshopController.cs`
- `Workshop_InteractableArea.cs`
- `Shop_InteractableArea.cs`
- `BossGate_InteractableArea.cs`
- `InteractableArea.cs`
- `InteractableMenu.cs`
- `InteractableTextBox.cs`
- `InteractableFeedback.cs`
- `InteractableMenuButton.cs`
- `InteractableMenuNavigatable.cs`

---

## **7. Game Tools & Debugging**
### **7.1. Editor & Debugging**
- `DebugTools.cs`
- `GameEditor.cs`
- `GameEditorData.cs`
- `CustomScriptTemplate.cs`
- `SkillTreeCellEditor.cs`
- `CustomEditorJobController.cs`
- `CustomCLITool.cs`
- `SetValueForCollectionElementsCommand.cs`
- `GarbageCollectorCleaner.cs`
- `ReadOnlyPropertyDrawer.cs`
- `GridAssignerEditor.cs`
- `LevelGeneratorEditor.cs`
- `RoomPainterEditor.cs`
- `LaserRenderer_Editor.cs`
- `MapTileEditor.cs`
- `WaveDataEditor.cs`
- `EnemiesGameEditorPage.cs`
- `ScenesGameEditorPage.cs`
- `MainGameEditorPage.cs`
- `LevelGameEditorPage.cs`
- `PlayerGameEditorPage.cs`
- `BaseGameEditorPage.cs`
- `EGameEditorPageTag.cs`
- `CheatsManager.cs`
- `Cheat.cs`
- `CheatButton.cs`
- `CheatCell.cs`
- `CheatsParent.cs`
- `Cheat_AddBossKey.cs`
- `Cheat_AddSkillPoints.cs`
- `Cheat_Boost.cs`
- `Cheat_ChargeSuper.cs`
- `Cheat_CoinsRefill.cs`
- `Cheat_DestroyEnemies.cs`
- `Cheat_Invincibility.cs`
- `Cheat_KillPlayer.cs`
- `Cheat_RefillEnergy.cs`
- `Cheat_ReplenishHealth.cs`
- `Cheat_RevivePlayer.cs`
- `Cheat_SpawnWorkshop.cs`
- `Cheat_TakeDamage.cs`
- `Cheat_ToggleSuper.cs`
- `PlaytestCheats.cs`

### **7.2. Object Pooling & Optimization**
- `PoolingManager.cs`
- `PoolObject.cs`
- `PoolObjectLoader.cs`
- `PoolableParticlesReference.cs`
- `GarbageCollectorCleaner.cs`

---

## **8. Miscellaneous (Others)**
These scripts have ambiguous names or unknown functionality.
- `SerializableDictionary.cs`
- `Empty.cs`
- `Brock.cs`
- `NoneDeflections.cs`
- `IManager.cs`
- `AllowCreationIfNull.cs`
- `ChanceSelector.cs`
- `WorkshopSpawnBasedOnPlayersNumber.cs`
- `AmmunationData.cs`
- `Clonable.cs`
- `Constants.cs`
- `Singleton.cs`
- `StateMachine.cs`
- `ReportManager.cs`
- `HierarchyIcon.cs`
- `ParticlesChildDetacher.cs`
- `UnitParts.cs`
- `TankBody.cs`
- `TankCarrier.cs`
- `TankTurret.cs`
- `VanguardAdditionalInfo.cs`
- `SummonAIController.cs`
- `SummonMovement.cs`
- `SummonShooter.cs`
- `SummonStateType.cs`
- `SummonAttackState.cs`
- `SummonFollowState.cs`
- `SummonIdleState.cs`
- `SummonMoveState.cs`
- `SummonStandbyState.cs`
- `Break.cs`
- `ComponentsBreak.cs`
- `CustomDebugger.cs`
- `Debugger.cs`
- `Helper.cs`
- `LookAtCamera.cs`
- `Pool.cs`
- `ReadOnlyProperty.cs`
- `AssetUtils.cs`
- `BreakEditor.cs`
- `ComponentsBreakEditor.cs`
- `SerializedPropertiesHelper.cs`

---