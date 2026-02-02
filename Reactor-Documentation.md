# Reactor Types - Used to determine what fuels are used
1 - Standard Fission Reactor
2 - Molten Salt Reactor or Gas-Core reactor
4 - Pebble-Bed or Dusty-Plasma

# Standard Fission Reactors
Use name = InterstellarFissionReactor and type = 1
# Molten Salt Reactors - Unique modules
	MODULE
	{
		name = InterstellarMoltenSaltReactor

		electricPowerPriority = 3 			// determines power production priority for connected generator

		reactorMainFuelMaxAmount = 250 // Amount of primary fuel the reactor contains (Depends on fuel cycle)
		reactorSpeedMult = [value] // How quickly the reactor can change its reaction rate
		showForcedMinimumThrottle = true

		upgradeTechReqMk2 = Upgrade Name // If you want to have part upgrades, add this, if no upgrades desired, do not add this line

		coreTemperatureMk1 = 1600 // Core temperature in k, this impacts the Isp of rocket nozzles, and the thermodynamic efficiency of electrical generation

		basePowerOutputMk1 = 450 // Raw Power Output in MW

		minimumThrottleMk1 = 0.135 // 

		fuelEfficencyMk1 = 1 // If you want your reactor to use more or less fuel than what is listed in the 

		thermalPropulsionEfficiency = 1			// can use thermal propulsion, if lower than 1, reduced efficiency
		plasmaPropulsionEfficiency = 0			// cannot use plasma nozzle
		chargedParticlePropulsionEfficiency = 0		// cannot use magnetic nozzle

		thermalEnergyEfficiency = 1			// can use thermal power generator, if lower than 1, reduced efficiency before conversion
		plasmaEnergyEfficiency = 0			// cannot use MHD generator
		chargedParticleEnergyEfficiency = 0		// cannot use direct power generator

		supportedPropellantAtoms = [value] 			// Will be elaborated upon when propellants discussed
		defaultSupportedPropellantTypes = [value]		// Will be elaborated upon when propellants discussed

		radius = 2.5 // Used for power converters
		partMass = [Whatever the mass is]
		reactorType = 2 // Don't mess with this unless you want some REALLY weird stuff
		upgradeCost = 60
		consumeGlobal = false
		updateModuleCost = true
		bonusBufferFactor = 1				// Additional reserve power

		canBeCombinedWithLab = true			// Can use a nuclear fuel processor and associated fuel modes
		canBreedTritium = true
		canChangeMaxAmounts = false

		engineHeatProductionMult = [Value] 			// Thermal engine heat production multiplier
		heatTransportationEfficiency = 0.95		// Molten Salt is very good at transfering heat
		thermalProcessingModifier = 1			// influences mass to connected electric generators

		neutronEmbrittlementLifepointsMax = [value]	// Determines resistance against neutron Embrittlement - 1000 is relatively decent

		powerScaleExponent = 3.644			// Determines how power scales with size (default 3)
	}
	MODULE
	{
		name = InterstellarFuelSwitch
		resourceGui = Resources
		resourceNames = Actinides,Protactinium-233
		resourceAmounts = 500,50
		initialResourceAmounts = 0,0
		basePartMass = 8
		adaptiveTankSelection = false
		displayTankCost = false
		displayWetDryMass = false
		updateModuleCost = false
		returnDryMass = false
		orderBySwitchName = false
		showTankName = false
		showInfo = false		
		hasGUI = false
	}

	RESOURCE
	{
		name = ThermalPower
		amount = 0
		maxAmount = 1000
		isTweakable = false
		hideFlow = false
	}

	RESOURCE
	{
		name = WasteHeat
		amount = 0
		maxAmount = 80000
		isTweakable = false
		hideFlow = false
	}

	RESOURCE
	{
		name = Lithium6
		amount = [amount]
		maxAmount = [amount]
	}

	RESOURCE
	{
		name = Uranium-233
		amount = [amount]
		maxAmount = [amount]
	}

	RESOURCE	// Affects neutron poisoning
	{
		name = Actinides
		amount = 0
		maxAmount = [Amount close to the other amounts]
		isTweakable = false
		isVisible = false
		hideFlow = true
	}

	RESOURCE
	{
		name = Protactinium-233 // Decays to U-233 which can be used in other reactors
		amount = 0
		maxAmount = [amount]
		isTweakable = false
	}

	RESOURCE
	{
		name = Beryllium
		amount = 0
		maxAmount = [amount]
		isTweakable = false
	}

	MODULE
	{
		name = IntegratedRadiator
	}

	MODULE //Pa-233 --> U-233
	{
		name = FNRadioactiveDecay
		name = ModuleElementRadioactiveDecay
		halfLifeInDays = 26.975
		resourceName = Protactinium-233
		decayProduct = Uranium-233
		canConvertVolume = false
	}

	MODULE // Tritium breeding can be used to produce 3He slowly
	{
		name = FNRadioactiveDecay
		halfLifeInYears = 12.26
		resourceName = Tritium
		decayProduct = Helium3
		canConvertVolume = false
	}
}
# Gas Core Reactors
	MODULE
	{
		name = InterstellarFissionReactor

		upgradeTechReqMk2 = [upgrade if you use those]

		basePowerOutputMk1 = 1060.66 // Raw power output in MW

		minimumThrottleMk1 = 0.0005657 // Minimum throttle reactor can be run at while still being online

		coreTemperatureMk1 = 25000 // Core temperature in k, impacts efficiency of converters and engines

		supportMHD = true				// determens if the core temperature is is used instead of charged particle ratio

		animName = FIRGaCoGlowAnim

		radius = 2.5 // Used for converters
		partMass = [whatever the part weighs]
		consumeGlobal = false
		reactorType = 2

		reactorSpeedMult = 0.2 				// Modifies time to spool up or down
		bonusBufferFactor = 1
		fuelEfficiency = 0.5				// Fuel efficiency compared to values in ReactorFuels config
		upgradedFuelEfficiency = 0.5			// Fuel efficiency compared to the values in the ReactorFuels config
		temperatureThrottleExponent = 1

		heatTransportationEfficiency = 0.7		// Difficult to transfer heat
		hotBathTemperature = 3200 // Effective hot bath temperature for converters

		engineHeatProductionMult = 1.5 			// How much is the engine heat production altered
		plasmaHeatProductionMult = 0.5 // How much do plasma nozzles heat up (damaging heat)
		engineWasteheatProductionMult = 3		// modifies amount of wasteheat produced by engine
		plasmaWasteheatProductionMult = 1 // modifies amount of wasteheat

		thermalPropulsionEfficiency = 0			// cannot use thermal nozzle power
		plasmaPropulsionEfficiency = 1			// can use plasma nozzle at full power
		chargedParticlePropulsionEfficiency = 0		// cannot use magnetic nozzle

		thermalEnergyEfficiency = 0			// cannot be used thermal generator 
		plasmaEnergyEfficiency = 1			// can use MHD generator at full power	
		chargedParticleEnergyEfficiency = 0		// cannot be used with direct converter

		maxGeeForceFuelInput = 1
		neutronEmbrittlementLifepointsMax = 100

		supportedPropellantAtoms = [value] 			// See Propellants
		supportedPropellantTypes = [value]  			// See Propellants

		hasBuoyancyEffects = true
		geeForceThreshHold = 0.2
		geeForceMultiplier = 2
		geeForceExponent = 2
		minGeeForceModifier = 0.01

		hasOverheatEffects = true
		overheatThreshHold = 0.2
		overheatMultiplier = 2
		overheatExponent = 2
		minOverheatModifier = 0.01

		mayExhaustInAtmosphereHomeworld = false
		mayExhaustInLowSpaceHomeworld = true

		electricPowerPriority = 2 			// determines power production priority for connected generator

		canDumpActinides = true				// allows you to dump the core tp get rid of actinides
	}

	RESOURCE
	{
		name = ThermalPower
		amount = 0
		maxAmount = 1000
	}

	RESOURCE
	{
		name = WasteHeat
		amount = 0
		maxAmount = 1000
	}

	RESOURCE
	{
		name = Uranium-233
		amount = 10
		maxAmount = 10
	}

	MODULE
	{
		name = FNResourceTransfer
		resourceName = Uranium-233
		showPriority = false
	}

	MODULE
	{
		name = IntegratedRadiator
	}
}
# Pebble Bed Reactors
	MODULE
	{
		name = InterstellarPebbleBedFissionReactor

		upgradeTechReqMk2 = // if you want upgrades put it here

		basePowerOutputMk1 = [value] // Raw power output in MW

		coreTemperatureMk1 = [value] // Core temperature in k, impacts thermodynamic efficiency and engine performance

		fuelEfficencyMk1 = [value] // Efficiency of fuel usage - Base KSPI uses 0.02 for the pebble bed reactor

		minimumThrottleMk1 = 0.045

		animName = PBRGlowAnim // if there is an animation for the reactor, list it here, not mandatory to have animations
		reactorType = 4 // Pebble Bed/Gas Core reactor
		partMass = 8
		radius = 2.5 // Used for converters

		reactorSpeedMult = 1				// Determines time required to to speed up to full throttle, higher is faster
		showForcedMinimumThrottle = true		// Determines if a minimumum throttle setting is visible
		heatThrottling = true				// Determines if reactor is negatively effected by WasteHeat buildup
		thermalRatioEfficiencyModifier = 0.81           // Impacts how negatively impacted the reactor is from WasteHeat buildup

		coreTemperatureWasteheatPower = 0.3
		coreTemperatureWasteheatModifier = -0.2
		coreTemperatureWasteheatMultiplier = 1

		thermalPropulsionEfficiency = 1			// can use thermal propulsion
		plasmaPropulsionEfficiency = 0			// cannot use plasma nozzle
		chargedParticlePropulsionEfficiency = 0		// cannot use magnetic nozzle

		thermalEnergyEfficiency = 1			// can use thermal power generator
		plasmaEnergyEfficiency = 0			// cannot use MHD generator
		chargedParticleEnergyEfficiency = 0		// cannot use direct power generator

		supportedPropellantAtoms = 511 			// any type of atom - Elaborated on under "Propellants"
		defaultSupportedPropellantTypes = 127		// any type of propellant - Elaborated on under "Propellants"

		hasAlternator = false

		electricPowerPriority = 4 			// determines power production priority for connected generator
	}

	MODULE
	{
		name = IntegratedRadiator
	}

	RESOURCE
	{
		name = ThermalPower
		amount = 0
		maxAmount = 2000
	}

	RESOURCE
	{
		name = ChargedPower
		amount = 0
		maxAmount = 2000
	}

	RESOURCE
	{
		name = WasteHeat
		amount = 0
		maxAmount = 500000
	}

	RESOURCE
	{
 		name = UraniumNitride
		amount = 100
		maxAmount = 100
	}

# Dusty-Plasma Reactors
Use Name = InterstellarFissionDP and type = 4
# 


# Specialized Modules - Modules which are only used on certain types of reactor

