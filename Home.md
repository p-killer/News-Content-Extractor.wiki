GDA Risk Engine Specification
Equity Linked Quant Team
August 12, 2014
Contents
1	Forewords	4
1.1	Notations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	4
1.1.1	Fixings	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	4
1.1.2	Volatility	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	4
1.1.3	Greek Units . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	4
1.2	ROX	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	5
1.3	Debugging . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	5
2	Greek Definitions	6
2.1	Bump size for spot related greeks . . . . . . . . . . . . . . . . . . . . . . . . . . . .	6
2.2	Delta-Like Risks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	6
2.2.1	Delta	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	6
2.2.2	DeltaFixed	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	9
2.2.3	DeltaSwim	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	9
2.2.4	DeltaSkew . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	9
2.2.5	DeltaFixing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	9
2.2.6	DeltaIntraday . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	9
2.2.7	EquityDelta . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	10
2.3	Partial Delta Like Risks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	11
2.3.1	PartialDelta . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	11
2.3.2	PartialDeltaFixed	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	12
2.3.3	PartialDeltaSwim . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	12
2.3.4	PartialDeltaSkew . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	12
2.3.5	PartialDeltaIntraday . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	12
2.3.6	PartialDeltaFixing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	13
2.3.7	PartialDeltaMelt . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	13
2.3.8	PartialDeltaFreeze . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	13
2.4	Gamma Like Risks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	14
2.4.1	Gamma . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	14
2.4.2	Gamma5	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	15
2.4.3	GammaSwim . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	15
2.4.4	GammaFixed . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	15
2.4.5	GammaFixing	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	15
2.5	Partial Gamma Like Risks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	17
2.5.1	PartialGamma . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	17
2.5.2	PartialGammaFixed . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	17
2.5.3	PartialGammaSwim . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	17
2.5.4	ParallelGamma . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	18
2.5.5	ParallelGamma5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	18
2.5.6	PartialGammaFixing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	18
2.5.7	CrossGamma . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	18
2.6	Vega-like greeks – All are `a la RAM . . . . . . . . . . . . . . . . . . . . . . . . . .	20

2.6.1	Vega and RAMVega . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	20
2.6.2	Vega5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	20
2.6.3	VegaUp5	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	20
2.6.4	VegaDown5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	21
2.6.5	VegaConvexity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	21
2.6.6	VegaEnvelope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	21
2.6.7	PartialVegaEnvelope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	21
2.6.8	GDAVegaEnvelope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	21
2.6.9	VegaEnvelopeUp5	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	21
2.6.10	VegaEnvelopeDown5 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	22
2.6.11	EnvVegaConvexity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	22
2.6.12	VegaEnvelopeUp and VegaEnvelopeDown . . . . . . . . . . . . . . . . . . .	22
2.6.13	VegaSkew . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	22
2.6.14	PartialVegaSkew . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	24
2.6.15	SkewRisk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	24
2.6.16	SkewRiskByMaturity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	25
2.6.17	VegaByMaturityByStrike	. . . . . . . . . . . . . . . . . . . . . . . . . . . .	25
2.6.18	Basis Greeks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	26
2.6.19	VolDecay . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	26
2.7	Partial Vega-like greeks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	27
2.7.1	PartialVega and PartialRAMVega	. . . . . . . . . . . . . . . . . . . . . . .	27
2.7.2	PartialVegaByMaturity	. . . . . . . . . . . . . . . . . . . . . . . . . . . . .	27
2.7.3	PartialVolga . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	30
2.7.4	PartialVanna . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	30
2.7.5	PVega – Hvol Volatility & Skew Risk . . . . . . . . . . . . . . . . . . . . . .	30
2.7.6	Vol greeks and baskets . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	31
2.7.7	Index spot . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	31
2.8	Time-like Risks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	32
2.8.1	Theta . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	32
2.9	Rate-like Risks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	33
2.9.1	Rho . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	33
2.9.2	PartialRho	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	33
2.9.3	PartialRhoByMaturity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	33
2.9.4	PartialBaseRateRisk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	33
2.9.5	PartialFundingRateRisk . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	34
2.9.6	PartialTenorBasisRateRisk	. . . . . . . . . . . . . . . . . . . . . . . . . . .	34
2.9.7	PartialTenorBasisRateRiskByInst . . . . . . . . . . . . . . . . . . . . . . . .	34
2.10	Vol Cube Risks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	35
2.10.1	VolCubeVega . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	35
2.10.2	VolCubeVegaNoTransform . . . . . . . . . . . . . . . . . . . . . . . . . . . .	35
2.10.3	VolCubeVegaByExpiry . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	35
2.10.4	LNVolCubeVegaByExpiry . . . . . . . . . . . . . . . . . . . . . . . . . . . .	35
2.10.5	VolCubeVegaMatrix . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	35
2.11	Dividend-Like Risks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	36
2.11.1	DivDelta	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	36
2.11.2	DivRisk . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	36
2.11.3	PartialDivRiskByMaturity . . . . . . . . . . . . . . . . . . . . . . . . . . . .	37
2.11.4	DivConvexity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	37
2.12	Correlation greeks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	38
2.12.1	CegaShift – new GDA greek . . . . . . . . . . . . . . . . . . . . . . . . . . .	38
2.12.2	CegaSqueeze – new GDA greek . . . . . . . . . . . . . . . . . . . . . . . . .	38
2.13	Other measures . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	39
2.13.1	PV	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	39
2.13.2	PVMCError	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	39

2.13.3	ImpliedVol	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	39
2.13.4	ExpectedDuration . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	39
2.13.5	ExpectedLife . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	39
2.14	Model-specific Greeks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	40
2.14.1	DebtDelta . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	40
2.14.2	FwdSkewByMaturity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	40
2.14.3	VolVolBetaByMaturity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	40
2.14.4	VIXVol-like Risks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	41
2.14.5	ConvexityAdjustmentGreek . . . . . . . . . . . . . . . . . . . . . . . . . . .	41
2.15	Forward Greeks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	41
2.16	FXGreeks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	41
2.16.1	FXPartialDelta . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	41
2.16.2	FXPartialGamma	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	42
2.16.3	FXPartialVega . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	42
3	ScenarioGenerator	43
3.1	Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	43
3.2	Emulate ROX mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	43
3.3	Intrinsic on Expiry . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	43
3.4	Parameters	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	43
4	ROX	44
4.1	Expand To Leaves . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	44
4.2	Scenario Usage . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	44
4.3	GDA Display Object . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	44
4.3.1	Collateralspreadsensitivity . . . . . . . . . . . . . . . . . . . . . . . . . . . .	44
4.4	Delta Val. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	45
4.5	Single Underlying / Multi Underlyings models in ROX . . . . . . . . . . . . . . . .	45
4.6	Greeks Output Format . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	45
5	Source Code Information	46
5.1	Class Hierarchy . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	46
5.2	Key Methods Explained . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	46
5.2.1	( . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	46
5.2.2	( . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	46
5.3	Classic Framework of a Greek . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	46
5.4	Blips and SuperBlips . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	46
6	Future	47
6.1	Short Comings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	47
6.2	List of Bugs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	47
6.3	List of Improvements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	47
6.4	List of New Developments	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	47
6.5	Table of Basic Greeks	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	48
6.6	Table of Partial Greeks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	49
6.7	Table of FX Greeks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	49
6.8	Table of RAM/ROX-style Greeks . . . . . . . . . . . . . . . . . . . . . . . . . . . .	50
6.9	Table of Parametric Vol Greeks . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	51
6.10	ChangeLog	. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .	52
Chapter 1
Forewords
1.1	Notations
All of the following greeks, unless otherwise stated, are compatible with vector of products, for performance reasons.
1.1.1	Fixings
Fixing behaviour can be of the following:
•	As Marked: Product’s fixing schedule is left unchanged
•	Float or Melt : all today’s fixing value are unset
•	Freeze: all today’s fixing value are set to the current spot level
1.1.2	Volatility
Volatility dynamics can be of the following:
•	Free: Volatility is left unchanged.
•	Floating: the volatility strikes are given as a proportion of the reference spot/forward. Hence the vol doesn’t change when the spot is bumped.
•	Fixed: the volatility strikes are fixed numbers. Hence the vol will change when the spot is bumped, since a different volatility will be read from the volatility surface.
1.1.3	Greek Units
Whenever possible, one can select one of the following units:
•	Greeks in dollars : greek in value will be converted to USD: e.g. Delta Val in ROX when asking delta on a position object
•	Greeks in shares : greek will be dividend by composite spot(s): e.g. PartialDelta (ShareDelta)
•	Greeks in paycurrency : greek in value in the payment currency of the instrument: e.g.
Delta Cash
1.2	ROX
In ROX:
•	If ExpandToLeaves = false, the greeks are plain (i.e. not partial)
•	If ExpandToLeaves = true, the greeks are partial i.e. expanded to the leaves of the basket/index underlying.
1.3	Debugging
All of the following greeks can be verified on a spreadsheet by changing the market data. Useful functions are:
•	gdaModifyAsset()
•	gdaModifyProduct()
•	curry dictionaries 
Chapter 2
Greek Definitions
2.1	Bump size for spot related greeks
The bump size (h) for the spot related greeks (deltas, gammas etc.) depends on the product. Historically, all instruments had their own spot bumps which were very different. However in an effort to uniform the bumps size, rougly all PDE-based product should have a bump of 1% bump, MC-based product 2% and closed formula products have 0.01%.
We keep some exception (ex: PDP) when we want to have customized bump size and some products are not migrated yet (mainly because they are not used anymore). The current code check if there is an uniform bump available for the product and use it, if not use the historical one. See Table 2.1 for both values.
2.2	Delta-Like Risks
2.2.1	Delta
Delta is calculated by bumping the natural spot relatively up and down on all equity underlyings simultaneously:
	 	(2.1)
where
•	S is the natural spot (resp. spots) for single underlying (resp. multi-underlying) products.
•	h is the relative spot bump factor and varies per product, see Table 2.1.
•	The divisor has the following behaviour:
–	If emulateROX = false, then delta is a Delta Cash (i.e. divisor = 1), regardless of product type and number of underlyings, see Section 3.2. This delta is in units of local currency. In Excel, this is the default case.
–	If emulateROX = true, then divisor follows the ROX behaviour(c.f. getROXSpot()):
∗ divisor = 1: if the product is considered multiunderlying, delta is a Delta Cash (in local currency).
∗ divisor = CompositeSpot: if the product’s model is considered single underlying, delta will be a Delta Share. If the underlying is a rebalancing basket, then the basket will be rebalanced and the new basket spot computed. For ADR stocks, the composite spot will be divided by the sharesDivisor.
–	Examples of products’ models see Table 4.1,
∗ Multi underlying products: MCS, ICC ...
∗ Single underlying or basket products : CFC, EDD etc.
The rational for those differences is as follows:
–	Delta Share, expressed in number of shares, corresponds exactly the mathematical definition :  
–	Delta Cash is the only clear unit for multi-underlying products, because in general there’s no single spot to divide with.   doesn’t make sense in this case.
However, notice that PartialDelta is always a Delta Share. Hence in Excel, we have the following (for non-quanto products):
	delta = X weigthi ∗partialDeltai ∗compositeSpoti	(2.2)
∀assets
•	Vol dynamics. The vol dynamics depend on how the volatility surfaces are marked. i.e. The vol stays constant if the vol surface is marked as floating and changes if it’s marked as fixed.
•	Dividends. Proportional and mixed dividends are recomputed after the spot bump unless the dividend schedule has an explicit reference spot marked.
•	Fixing behaviour. If the product has fixing events on the valuation date the fixings are left as-marked.
•	Baskets. If the underlying is a rebalancing basket, then the rebalanced basket spot is used in the divisor. If the product contains fixings on the basket, then rebalanced basket spot will be recalculated.
•	Expand to leaves. For ’expand-to-leaves’ behaviour see PartialDelta.
•	FX Asset: No FX Delta will be returned by Delta, but only by FXPartialDelta
User Notes:
•	This symmetric definition is more precise than an Up or Down shift, since it is of order 2.
•	To formalize, with SN for natural spot and SC for composite spot, we have:
	Delta := DeltaInShare 	(2.3)
CashDelta = DeltaInShare∗CompositeSpot 
because bumping relatively the natural spot is equivalent to bumping the composite spot.
Implementation Notes:
•	Proposals: It’s been proposed that the bump size for all products should be identical.
RAM-compatible definition
Table 2.1: Spot bump sizes for each product
	Product	Historical Spot bumps	Uniformed Spot Bumps
	default	0.01	0.01
EA	Asian closed form (default)	0.005	
EA	Asian local vol PDE	0.02	
ACR	AutoCallRainbow	0.02	
ADD	AmericanOptionModel	0.005 within 1yr, 0.01 otherwise	
AMX	AssetMax	0.02	
ATR	AverageTargetRedemptionNote	0.02	
BAR	BarrierOptionModel	0.02	0.01
BER	Bermudan	0.02	
BPO	BanquePosteOption	0.02	
CAN	CallableNote	0.03	0.02
CMA	CallableNoteMultiAsset	0.03	0.02
CPPI	CPPI New York	0.001	
CSW	CorrelationSwap	0.02	0.01
DSP	Dispersion	0.02	
EDD	EuropeanOptionModel	0.005	
ESA	Escalator	0.04	0.02
FLX	Flex	0.01	0.02
GEB	GuaranteedEquityBond	0.03	0.01
KLI	KnockInLockIn	0.02	
LBA	LookBackAsian	0.02	
LBD	LookBackDispersion	0.02	
LBN	LookBackNote	0.02	
LVC	LeverageCertificate	0.02	
MCS	MonteCarloScript	0.02	
MMN	MultiAssetMultiCouponNote	0.02	
MXA	MaxAsiaOption	0.04	0.02
PDP	PremiumDisposalProgram	a	
POD	Podium	0.02	
RAC	RangeAutoCall	0.02	
RON	RebalancedOutPerformanceNote	0.02	
RTT	ProductsRotator	0.02	
SFL	SuperFlex	0.02	
SVW	SyntheticVariancesWap	0.005 within 1yr, 0.01 otherwise	
SWG	SwingOption	0.02	
TRN	TargetRedemptionNote	0.02	
VSF	VIXFuturesOption	0.01	
VSW	VarianceSwap	0.02	0.01
VWP	VolumeWeightedAveragePrice	0.005	0.01
WMV	ConditionalRangeAccrualNote	0.02	
WOV	MultiAssetVariableRedemptionNote	0.02
a
Product bump size determined from PDE grid
* getSpotBumpFactor() is Defaulted to 1% and overwritten at the product level getSpotBumpFactorUnif() is Defaulted to be getSpotBumpFactor() and overwritten at the product level.
By Default, getSpotBumpFactorUnif() is used as before was getSpotBumpFactor().
Cf section of this document dedicated to spot-related bump size.
2.2.2	DeltaFixed
Same as Delta but the vol dynamics of all underlying equity vol surfaces is set to fixed (i.e. the vol for a given strike does not change when spot is bumped, also called Black-Sholes Delta).
RAM-compatible definition
2.2.3	DeltaSwim
Same as Delta but the vol dynamics of all underlying equity vol surfaces is set to floating (i.e. ATM vol does not change when spot is bumped).
RAM-compatible definition
2.2.4	DeltaSkew
Same as Delta but the vol dynamics of all underlying equity vol surfaces is set to floating with lambda dynamics. (lambda = 1, see HVol Document for details).
RAM-compatible definition
2.2.5	DeltaFixing
Same as Delta but if there are any fixings on the valuation date, they are set to the current spot level. Also sometimes called DeltaFreeze. User Notes:
•	Products: Differences from delta only for VSW, Asians and those products, that have fixings (e.g. Monte Carlo Products ...).
Implementation Notes:
•	Speed improvements: if the product has already a fixing (setting today’s fixing has no impact), reuse possibly cached results of Delta.
RAM-compatible definition
2.2.6	DeltaIntraday
DeltaIntraday measures a change in delta due to a fixing at the close. The definition is:
•	in emulate ROX mode : DeltaIntraday = Delta (except for VSW)
•	otherwise : DeltaIntraday = Delta−DeltaFixing
User Notes: DeltaIntraday is hence
•	the delta to be hedged on a fixing date or a restriking date for path depedent products e.g. cliquets.
•	the change in Delta that would occur if any fixings on the valuation date, that are not yet set, would be set to the current spot level.
Implementation Notes:
•	Warning: partialDeltaIntraday is different then partialDeltaIntraday because it has a different greek units (greeks in USD) when emulate rox = false.
RAM-compatible definition
2.2.7	EquityDelta
Equity Delta is to measure the delta decay from a future date (t + n) to today (t). This greek is a bit different than the others, since it is not called with a request, but has its own functor : gdaEquityDelta(). GdaEquityDelta is basically just a partialDelta, where the user can customize the following:
•	Volatility Dynamics:
–	Volstrikes free (default)
–	Floating (strikes are proportional to the reference spot) – Fixed (strikes are fixed with respect to the reference spot)
•	Fixing Treatments:
–	AsMarked (default)
–	Float (all fixings are unset)
–	Freeze (all fixings are set)
•	Greeks Units:
–	Greeks In Dollars
–	Local Currency (in the pay currency of the deal) (default)
–	Greeks In Shares (expressed as a ratio of the composite spot)
EquityDelta is a general delta where all combination of future dates / volStrikes / fixings / units can be achieved. For example:
•	Delta Decay is defined as
DeltaDecay = DeltaFloatT+1 −DeltaTFreeze
–	DeltaTFreeze is today’s delta with, if present, tonight’s fixing set at the current spot level (time t fixing is freeze).
–	DeltaTFloat+1 is tomorrow’s delta with, if present, today’s fixing set at the current spot level (time t fixing is freeze) and tomorrow’s fixing unset (time t+1 fixing is float).
•	partialDeltaIntraday is defined as :
PartialDeltaIntraday = EquityDelta(greeksindollars)−EquityDelta(fixingsset,greeksindollars)
User Notes:
•	Delta Decay is used by traders to measure the change in delta due to a shift in time to tomorrow, once that the tonight’s fixing is set.
•	In comparison, during the day, DeltaIntraday is used by traders to measure the change in delta due to a fixing at tonight’s close.
Implementation Notes:
•	On a spreadsheet, EquityDelta has the same default parameters than Delta.
•	The time shift is using the code for Theta.
•	Theta will set the any fixings on the valuation date to the current spot level.
GDA definition, not available in RAM
2.3	Partial Delta Like Risks
2.3.1	PartialDelta
Sensitivity of PV with respect to each of the all underlyings spot, determined by finite differences.
PV S	h	PV S	h Deltascale	(2.5)
•	Si is the natural spot: only Si is bumped, the rest is not changed.
•	Scale is expressing the units of greeks:
–	Greek in dollars scale =	 1
–	Greek in shares (Default) : scale = compositeSpot (Delta Share is the default).
–	Greek in paycurrency : scale = 1.0. It will then be the Partial Delta Val in the local pay currency: Delta Cash.
•	For spot bump sizes h, see Table 2.1.
•	For vol dynamics see Delta.
User Notes:
•	Notice that partialDelta is defaulted to a Delta Share (i.e. divided by composite spot). It corresponds exactly to the mathematical definition :  
•	If the product is on a single underlying, it will share the cached results with Delta().
•	As an ADR asset is yet modelized as a basket, if an ADR asset is present, then the returned partial delta will be at the leaf level of the basket, not at the ADR level. The delta at the ADR level will be the obtained partial delta at the leaves level divided by the ADR factor.
•	FX Asset: No FX Delta will be returned by Delta, but only by FXPartialDelta
•	For single underlying models (e.g. EDD on basket), we have the following:
	delta = X weigthi ∗partialDeltai ∗compositeSpoti	(2.6)
∀assets
•	For multi-underlying models (e.g. MCS), we have the following:
	delta = X partialDeltai	(2.7)
∀assets
Implementation Notes:
•	If partialDelta(volstrikes free) was requested, it might share results with either fixed or swim depending on the type of volatilites in the product.
•	ModifyVolStrikes() is expensive on non-UseInput baskets
•	getpartialDelta() will be used for all those greeks: partialDelta, partialDeltaSwim, partialDeltaSkew, partialDeltaFixed, partialDeltaFreeze, partialDeltaMelt.
RAM-compatible definition
2.3.2	PartialDeltaFixed
Same as PartialDelta but the vol dynamics of all underlying equity vol surfaces is assumed to be fixed (i.e. the vol for a given strike does not change when spot is bumped, also called Black-Sholes Delta).
RAM-compatible definition
2.3.3	PartialDeltaSwim
Same as PartialDelta but the vol dynamics of all underlying equity vol surfaces is assumed to be floating (i.e. ATM vol does not change when spot is bumped).
RAM-compatible definition
2.3.4	PartialDeltaSkew
Same as PartialDelta but the vol dynamics of all underlying equity vol surfaces is set to floating with lambda dynamics (lambda = 1, see HVol Document for details).
RAM-compatible definition
2.3.5	PartialDeltaIntraday
PartialDeltaIntraday definition has 2 cases :
•	in emulate ROX mode : PartialDeltaIntraday = PartialDelta (except for VSW)
•	otherwise : PartialDeltaIntraday = PartialDelta$ −PartialDeltaFixing$
It is hence the change in PartialDelta that would occur if any fixings on the valuation date, that are not yet set, would be set to the current spot level. Also the partialdelta to hedge on a fixing date or a restriking date for cliquets.
User Notes:
•	Warning: In Excel, the units of PartialDeltaIntraday are in dollars. This is to obtain a partialDeltaIntraday Val. when applied to a position, as a position will multiply by notional and leverage.
•	RAM behaviour was to have PartialDeltaIntraday equivalent to PartialDelta. This behaviour can be changed when in Excel with the emulate rox mode = false.
Implementation Notes:
•
PartialDeltaIntradayi = (PartialDelta$i(product)−PartialDeltaFixing$i(product))positionleverage
(2.8)
PartialDeltaIntradayi = (PartialDeltai(product)−PartialDeltaFixingi(product))SicompoFXUSDpositionleve
(2.9)
•	partialDelta should be applied on the product, because on the position Original Pos Val is having an impact.
Business Usage. This greek is provided for the expiry and fixing report used by Julien Leonard and Daniel Cangemi (WCC and WCH books). The greek is applied to the positions object and gives PartialDeltaIntraday Val.
RAM-compatible definition
2.3.6	PartialDeltaFixing
Same as PartialDelta but any fixings on the valuation date are set to the current spot level.
RAM-compatible definition
2.3.7	PartialDeltaMelt
Same as PartialDelta but any fixings on the valuation date are unset. Also units are forced to be in shares, which is the default for partialDelta.
GDA definition, not available in RAM
2.3.8	PartialDeltaFreeze
Same as PartialDeltaFixing but units are forced to be in shares, which is the default for partialDelta.
GDA definition, not available in RAM 
2.4	Gamma Like Risks
2.4.1	Gamma
Gamma is calculated by simultaneously bumping the natural spot relatively up and down of all equity underlyings:
	Gamma :=  	(2.10)
•	S is the natural spot (resp. spots) for single underlying (resp. multi-underlying) products.
•	h is the relative spot bump factor and varies per product, see Table 2.1.
•	The divisor has the following behaviour:
–	If emulateROX = false, then gamma is a Gamma Cash (i.e. divisor = 1), regardless of product type and number of underlyings, see Section 3.2. This gamma is in units of local currency. In Excel, this is the default case.
–	If emulateROX = true, then divisor follows the ROX behaviour (c.f. getROXSpot()):
∗ divisor = 1: if the product is considered multiunderlying, gamma is a cash gamma (expressed in local currency).
∗ divisor = CompositeSpot: if the product’s model is considered single underlying, gamma will be a Gamma Share. If the underlying is a rebalancing basket, then the basket will be rebalanced and the new basket spot computed. For ADR stocks, the composite spot will be divided by the sharesDivisor.
–	Examples of products’ models see Table 4.1,
∗ Multi underlying products: MCS, ICC ...
∗ Single underlying or basket products : CFC, EDD etc.
•	Vol dynamics. The vol dynamics depend on how the volatility surfaces are marked. i.e. the vol stays constant if the vol surface is marked as floating and changes if it’s marked as fixed.
•	Dividends. Proportional and mixed dividends are recomputed after the spot bump unless the dividend schedule has an explicit reference spot marked.
•	Baskets. If the underlying is a rebalancing basket, then the rebalanced basket spot is used in the divisor. If the product contains fixings on the basket, then rebalanced basket spot will be recalculated.
•	Fixing behaviour. If the product has fixing events on the valuation date, the fixings are left as-marked.
•	Expand to leaves. For ’expand-to-leaves’ behaviour see PartialGamma.
User Notes:
•	The division by 100 is a convention (since usually h = 1%).
•	If PV and Delta were asked before, because of the cache, gamma comes for free (points +h, 0, -h have been computed).
Implementation Notes:
•	Proposals: It’s been proposed that the bump size for all products should be identical.
RAM-compatible definition
2.4.2	Gamma5
Change in Delta for a simultaneous relative 5% down shift on all equity spots:
Delta(S(1 − g)%)
	Gamma5 := Delta() −	 	(2.11)
divisor
where
•	if emluateRox = false, then divisor = 1−g. Normalization is required for cashDelta (see below).
•	if emluateRox = true, then
–	divisor = 1, if the product is considered single underlying or basket, then the delta will be in shares, so NO normalization is required.
–	divisor = 1−g, if the product is considered multi underlying, then delta is Delta Cash and normalization is needed. See section 4.1.
User Notes:
•	Explanation of normalization: if delta is in shares, no normalization is required: Gamma5 = DeltaVal() −DeltaVal(S∗95%) . But if delta is CashDelta (DeltaVal in ROX), then we need to normalize, since we have: Gamma5Val = DeltaVal() − DeltaVal 95%(S∗95%)
•	If divisor = 1, Gamma5 is exactly the same than parallelGamma5 except it is using delta and not on partialDelta
•	Gamma5 is more expensive than gamma since points h(1 − g), −h(1 − g) have to be newly computed. But points +h, -h were cached in Delta.
RAM-compatible definition
2.4.3	GammaSwim
Same as Gamma but the vol dynamics of all underlying equity vol surfaces is set to floating (i.e.
vol does not change when spot is bumped).
Usage. This greek was requested by flow risk and is available but not yet used in production.
GDA definition, not available in RAM
2.4.4	GammaFixed
Same as Gamma but the vol dynamics of all underlying equity vol surfaces is set to fixed (i.e. vol changes when spot is bumped).
Usage. This greek was requested by flow risk and is available but not yet used in production.
GDA definition, not available in RAM
2.4.5	GammaFixing
Same as Gamma but if there are any fixings on the valuation date, they are set to the current spot level.
User Notes:
•	Products: Differences from gamma only for VSW, Asians and those products, that have fixings (e.g. Monte Carlo Products ...).
Implementation Notes:
•	Speed improvements: if the product has already a fixing (setting today’s fixing has no impact), reuse possibly cached results of Gamma.
GDA definition, not available in RAM 
2.5	Partial Gamma Like Risks
2.5.1	PartialGamma
Convexity of PV to the spot of each of the underlyings determined by finite differences.
PV S	h	PV	PV S	h PartialGamma(2.12)
•	Si is the natural spot: only Si is bumped, the rest is not changed. Sic is the composite spot.
•	For spot bump sizes h, see Table 2.1.
•	Vol dynamics. The vol dynamics depend on how the volatility surfaces are marked. i.e. The vol stays constant if the vol surface is marked as floating and changes if it’s marked as fixed.
User Notes:
•	Notice that partialGamma is always a Gamma Share (i.e. divided by composite spot). It corresponds exactly to the mathematical definition :  
•	If the product is on a single underlying, it will share the cached results with Delta().
•	As an ADR asset is yet modelized as a basket, if an ADR asset is present, then the returned partial gamma will be at the leaf level of the basket, not at the ADR level. The gamma at the ADR level will be the obtained partial gamma at the leaves level divided by the ADR factor.
•	No scaling (like for PartialDelta) is available for now.
Implementation Notes:
•	If partialGamma(volstrikes free) was requested, it might share results with either fixed or swim depending on the type of volatilites in the product.
•	ModifyVolStrikes() is expensive on non-UseInput baskets
•	Function getpartialGamma() will be used for all those greeks: partialGamma, partialGammaSwim, partialGammaFixed, partialGammaFreeze, partialGammaMelt.
•	h: h := getSpotBumpFactorUp ()−2getSpotBumpFactorDn()
RAM-compatible definition
2.5.2	PartialGammaFixed
Same as PartialGamma but the vol dynamics of each underlying equity vol surfaces is set to fixed (i.e. vol changes when spot is bumped). Usage. This greek was requested by flow risk and is available, but not yet used in production.
GDA definition, not available in RAM
2.5.3	PartialGammaSwim
Same as PartialGamma but the vol dynamics of each underlying equity vol surfaces is set to floating (i.e. vol does NOT change, when spot is bumped). Usage. This greek was requested by flow risk and is available, but not yet used in production.
GDA definition, not available in RAM
2.5.4	ParallelGamma
Change in partial delta given central (symmetric) 1% simultaneous relative shifts on all the underlying spots:
PartialDeltai(S(1 + h)) −PartialDeltai(S(1 − h))
ParallelGammai :=	 	(2.13) 200h
ParallelGamma is hence a proxy for CrossGamma.
Notes:
•	Same as existing RAM definition
•	For spot bump size h, see Delta table.
•	Note that in the above definition, we are not dividing by Si2.
•	used points: +2h, 0, -2h
•	ROX request is IN SPECGAMMA
RAM-compatible definition
2.5.5	ParallelGamma5
Difference in partial delta between spot level shfited down by 5% for ALL underlyings and base spot level for all underlyings:
	ParallelGamma5i := PartialDeltai(S) −PartialDeltai(S(1 − g))))	(2.14)
where g = 5%
User Notes:
•	No normalisation like in the Gamma5 case, because partialDelta is by default a DeltaShare.
•	In Excel, for a single underlying product, we have ParallelGamma5 = Gamma5∗ 95%
RAM-compatible definition
2.5.6	PartialGammaFixing
Same as PartialGamma, but any fixings on the valuation date are set to the current spot level.
2.5.7	CrossGamma
Cross gamma terms on all pairs of equity underlyings are calculated by finite difference as follows:
CrossGammaij := CrossDerivative Scale
with
CrossDerivative  which is obtained by composing delta on Si and Sj, see Delta definition.
Notes:
•	Greeks units: Scale is expressing the units of greeks:
–	Greek in dollars scale  (default)
–	Greek in shares : scale = compoSpot i1compoSpotj
–	Greek in paycurrency : scale = 1.0
•	For spot bump sizes h, see table of bump sizes as for delta.
•	The division by 100 is a convention (since usually h = 1%).
•	Result is a matrix: rows are assets and columns are assets. So, CrossGamma doesn’t work for a vector of products.
Note that by symmetry
CrossGammaji := CrossGammaij
and by definition	(2.15)
CrossGammaii := 0	(2.16)
GDA definition, not available in RAM
Usage. This greek was requested by the exotic traders and QRM and is available in production, but not yet used. 
2.6	Vega-like greeks – All are `a la RAM
2.6.1	Vega and RAMVega
Vega and RAMVega are the sensitivity to volatility. All the vol surfaces for each asset are simultaneously shifted.
Vega is calculated by a 2-sided parallel shift on volatility.
	 1%	(2.17)
RAMVega is calculated by a single-sided parallel up-shift on volatility, as to reproduce the RAM definition of Vega.
	 1%	(2.18)
where the absolute shift h = 1%, unless otherwise stated.
User Notes:
•	The GDA symmetric definition is more precise than RAM as it is of order 2.
•	RAM being UP single sided only has not the problem of low volatility becoming negative, because of a large down bump.
•	Note that this definition is not dividing by h.
•	Vega is breaking down the risk at the lowest component level, unless there is a basket with vol marked as input. Then the basket vol will be bumped and not its component’s vol.
•	See Section 2.7.6 for treatment of basket underlyings.
Implementation Notes:
•	Limitation: If the volatility is lower than the bump size, the down shift will result in negative volatity levels.
•	The volatility level cannot be floored as it would create arbitrage on the local volatility.
RAM-modified definition
2.6.2	Vega5
PnL from a parallel absolute shift of +5% on all vol surfaces. See Section 2.7.6 for treatment of basket underlyings. User Notes:
•	Limitation : Vega5 is calculated by a single sided like for the RAM definition. It is hence different than the double sided Vega in GDA.
•	Usage : Vega5 was a QRM request.
RAM-compatible definition
2.6.3	VegaUp5
This is Vega under 5% shift in the spot price(s), i.e.
	VegaUp5 := Vega(S(1 + h))	(2.19)
where h = 5%
GDA definition, not available in RAM
2.6.4	VegaDown5
This is Vega under -5% shift in the spot price(s), i.e.
VegaDown5 := Vega(S(1 − h))
where h = 5%	(2.20)
GDA definition, not available in RAM
2.6.5	VegaConvexity
VegaConvexity is the change in vega under two-sided shift in volatility, i.e.
	VegaConvexity := 	(2.21)
where h is the same shift as used in Vega calculation, h = 1%
GDA definition, not available in RAM
2.6.6	VegaEnvelope
Sensitivity to the two-sided absolute shift on all equity vol surfaces:
	 1%	(2.22)
where
	 	(2.23)
h = 0.5%, t is a year fraction from the valuation date in the day count basis of the volatility surface, and t0 is 5 weeks expressed as a year fraction, specifically t0 = 35/365. Implementation Notes:
• see Section 2.7.6 for treatment of basket underlyings
2.6.7	PartialVegaEnvelope
PartialVegaEnvelope is the partial sensitivity to the two-sided absolute shift on just one equity vol surface:
	 1%	(2.24)
where f(t) is defined the same way as in previous section. In other words, like PartialVega, PartialVegaEnvelope is computed by shifting just one vol surface while holding all other vol surfaces unchanged. This Greek is applicable to products with multiple assets or products on basket underlyings.
2.6.8	GDAVegaEnvelope
The same definition as VegaEnvelope.
2.6.9	VegaEnvelopeUp5
This is VegaEnvelope under 5% shift in the spot price(s), i.e.
	VegaEnvelopeUp5 := VegaEnvelope(S(1 + h))	(2.25)
where h = 5%
2.6.10	VegaEnvelopeDown5
This is VegaEnvelope under -5% shift in the spot price(s), i.e.
	VegaEnvelopeDown5 := VegaEnvelope(S(1 − h))	(2.26)
where h = 5%
GDA definition, not available in RAM
2.6.11	EnvVegaConvexity
EnvVegaConvexity is the change in vega envelope under two-sided envelope shift in volatility, i.e.
EnvVegaConvexity :=  
where
	 	(2.28)
h = 0.5%, t is a year fraction from the valuation date in the day count basis of the volatility surface, and t0 is 5 weeks expressed as a year fraction, i.e. t0 = 35/365.
GDA definition, not available in RAM
2.6.12	VegaEnvelopeUp and VegaEnvelopeDown
These greeks were requested by the Flow Risk team, who had been calculating them internally, and wanted to move the calculation within the analytics library. They are defined as:
	VegaEnvelopeUp	 1%	(2.29)
	VegaEnvelopeDown	 1%	(2.30)
Where h and f(t) are as defined in the VegaEnvelope section 2.6.6.
GDA definition, not available in RAM
2.6.13	VegaSkew
PnL resulting from a skew shift on all equity volatility surfaces. Several manners of performing this operation have been proposed over time, the initial idea being
	 	(2.31)
where h = 10%.
t is the time between the valuation date to the date at which the volatility is asked. t has its
year fraction convention coming from the Volatility Structure (default Act/365F). The basic idea is that ATMVol doesn’t move. But 1Y skew moves such that:
•	90% strike vol moves up by 1% times σ(1y,Fwd).
•	80% strike vol moves up by 1% ∗ 2 times σ(1y,Fwd).
•	120% strike vol moves down by 1% ∗ 2 times σ(1y,Fwd).
While the purpose has remained the same, it has become quickly obvious that different volatility surface parameterizations require different implementation of this Greek. As such, the current implementations are as follows.
In the following cases the vegaskew is the difference between the original value and the value with the bumped skew:
	V egaSkew = PV (NoBump) − PV (SkewShift)	(2.32)
where PV (NoBump) is the valuation with the original volatility and PV (SkewShift) is the
valuation with the modified volatility with the following scenarios:
•	HVOL volatility parameterization
HVOL is bumping directly the skew parameter by an additive bump.
	 	(2.33)
where h = −0.1, K is the CashStrike, Ft is the forward at time t(the forward in the same currency as the volatility) and t is the time to maturity in the year fraction convention given by the volatility surface (i.e. Act/365F most of the cases).
– This definition shows zero vegaskew on ATMF option (K = Ft), as the bump size is zero.
•	SVI volatility parameterization
SVI offers a native shift on the SVL parameters which reproduces the effect of equation 2.31. The skew shift is performed by adding ∆ρ = 10% on all time slices of volatility :
ρ 7→ ρ + ∆ρ a 7→ a + bm∆ρ
This shift in a is required to keep the at-the-money volatility constant after the skew shift.
See Jim Gatheral’s document http://gelpweb.worldnet.ml.com/elp/technical notes/SkewRisk.pdf for more details on skew shift for SVI.
•	Quadratic volatility parameterization – ORC
We perform modifcation upon the corresponding ORC parameters as follows:
 
where x = Sref/S and h = −10%
A particular case of underlying is the basket: since its volatility might have been obtained from the components, it requires a special treatment. Please refer to section 2.7.6 for more details.
For completeness, we provide below the full documentation linked to this Greek, as given by the latest interoffice memorandum.
Usage. ORC is well adapted for illiquid markets. Highly used in HK (along with FlatVol).
RAM-compatible definition
Skew Risk (from RAM model notes)
This version of the specification corrects further errors noticed by Jining Han in addition to errors previously noted by Paul Dixon and relates the previously defined measures to actual volatility skews in the market. It also extends the previous version to deal with the (common) case where the Reference Spot in a volatility matrix with fixed vol skew differs from the current market level.
We note that, for most options markets, the skew is approximately independent of expiration if expressed as a function of distance from at-the-money in units of standard deviation (the “square root rule”). This motivates the definition of “skew delta” to be the sensitivity of the PnL to the following change in volatilities:
	∆vol(x,y) = −0.1 ×ATMVol 	(2.34)
where, S0 denoting the current spot and we have fixed the volatility factor at the 1 year ATM volatility level to ensure that “square root” symmetry is conserved by the transformation. Note this definition of skew risk is independent of the reference spot for fixed vol matrix, unlike the older definition. Unless reference spot is very different from the current spot, the two definitions should give roughly similar skew risk numbers. This prescription would have the effect of preserving the observed relationship between skews for different expirations and ensuring that at-the-money volatilities remain unchanged. The choice of the factor -0.1 gives an increase in the skew (low strike vol increase) that is of the same order of magnitude as the observed average daily change in skew for SPX.
Applying this to the volatility skew for a one year 90/100 put spread (K/S0 = 0.9), we get a volatility difference of 1% of the at-the-money volatility (e.g. 0.2% if ATM volatility is 20%).
RAM-compatible definition
2.6.14	PartialVegaSkew
ParialVegaSkew is the ”partial” version of VegaSkew defined in previous section. It is the PnL resulting from a skew shift on just one equity volatility surface, while holding all other vol surfaces unchanged. This Greek is applicable to products on multiple assets or products on basket underlyings.
2.6.15	SkewRisk
SkewRisk is the PnL resulting from a skew shift on all equity volatility surfaces. SkewRisk is similar to VegaSkew but with another definition:
	 	(2.35)
where h = 1%, K is the cash strike and t is the time from valuation date to the product maturity in the convention of the volatity year fraction.
User Notes:
•	The idea of this definition is to have a standard 10bp skew shift for 90/100 for a 1Y product.
•	This definition ensures that the at-the-money volatilities remain unchanged.
•	Unlike VegaSkew, it is not multiplying by the ATM volatility.
•	Like for HVOL, the spot and not a reference spot is used.
•	See Section 2.7.6 for treatment of basket underlyings.
Implementation Notes:
•	SkewRisk is performed using a scenario on the volatility irrespectively of the vol model.
GDA definition, not available in RAM
2.6.16	SkewRiskByMaturity
SkewRiskByMaturity is the bucketed version of SkewRisk. It has the same definition:
	 	(2.36)
where h = 1%, K is the cash strike and t is the time from valuation date to the tenor date in
the convention of the volatity year fraction.
User Notes:
•	SkewRiskByMaturity will sump up to SkewRisk.
•	The idea of this definition is to have a standard 10bp skew shift for 90/100 on the 1Y tenor.
•	This definition ensures that the at-the-money volatilities remain unchanged.
•	Unlike VegaSkew, it is not multiplying by the ATM volatility.
•	Like for HVOL, the spot and not a reference spot is used.
•	See Section 2.7.6 for treatment of basket underlyings.
Implementation Notes:
•	SkewRiskByMaturity is performed using a scenario on the volatility for each tenor.
GDA definition, not available in RAM
2.6.17	VegaByMaturityByStrike
Bucketed Vega also broken down by strike. User Notes:
• Under development
RAM-compatible definition
2.6.18	Basis Greeks
These Greeks are specific for variance derivatives products and are related to the variance swap basis that traders mark in the LogNormal model structure. User Notes:
•	BasisDelta : which is the first order sensitivity to the basis. It is the PNL due to the price change for a 0.1parallel move in the basis curve.
	BasisDelta = 0.5(PV (Up) − PV (Down))	(2.37)
•	BasisGamma : which is the second order sensitivity to the basis. It is the PNL due to the
BasisDelta change for a 0.1
BasisGamma = PV (Up) − 2PV + PV (Down)
• BasisExposure : which is the PNL due to setting the basis to zero.	(2.38)
BasisExposure = PV (zerobasis) − PV	(2.39)
RAM-compatible definition
2.6.19	VolDecay
VolDecay is a proxy for Theta based on the gamma. Its definition is :
	VolDecay GammaCashImpliedVol2	(2.40)
where GammaCash is defined as S2Γ.
User Notes:
•	The origin of this formula is when looking at the Black Scholes PDE, with zero interest rates, we have
	 	(2.41)
taking , we obtain the above formula.
Implementation Notes:
•	VolDecay will reuse cached results for Gamma and ImpliedVol.
Business Usage. This greek was asked by the flow traders / Flow Risk team.
GDA definition, not available in RAM
2.7	Partial Vega-like greeks
2.7.1	PartialVega and PartialRAMVega
PartialVega and PartialRAMVega are the partial sensitivity to volatility. As partial greeks, volatility surfaces are shifted one by one.
PartialVega is calculated by a symmetric 2-sided parallel shift on volatilities. This definition in GDA is different than in RAM.
	 1%	(2.42)
PartialRAMVega is calculated by a single UP-sided parallel shift on volatilities, as to reproduce partialVega definition from RAM
	 1%	(2.43)
where h is 1% unless otherwise stated. User Notes:
•	PVi is the PV where only asset Si has a bump volatility surface
•	One will notice that this definition is not dividing by h (as in the Vega definition). Hence the Vega is equal to the sum of the partialVega for each underlyings.
•	See section 2.7.6 for treatment of basket underlyings.
•	Performance: partialRAMVega and partialVega are re-using the same result for the UP shift. It is making sure that they would bump the same asset than RAMVega and Vega.
Implementation Notes:
•	For single underlying, partialVega will reuse the possibly cached results of Vega.
•	PartialVega is selecting the underlyings with getUnderlyings() whereas Vega is using getVegaAsset().
•	VegaAssets() should not be used because of ROX: the results dimension is different then e.g. partialDelta.
•	For a basket with input volatitility, partialVega is bumping the component vols, resulting in a zero partialVega.
•	Limitation: For a basket with input volatitility, Vega is bumping the basket input vol. So PartialVega doesn’t sum up to vega in this case.
•	Future Improvements : Any Input parameter should be the lowest level of partial greeks. So the partial vega should stop at the level of the basket if the vol is input. This is not completely finalized yet, and the refactoring will come at a later stage.
RAM-compatible definition
2.7.2	PartialVegaByMaturity
PartialVegaByMaturity is the Vega Term structure (the bucketed PartialRAMVega to be precise).
For each bucket, an UP blip of 1% absolute is applied to the volatility surface. The calculation is as follows:
•	A parallel shift of size h on the entire vol surface of the current asset is applied, giving us PV0 (result is equivalent to partialRAMVega for that asset).
•	For each tenor, a triangle based perturbation of the form shown in Figure 2.1 is made, giving us PVi.
•	Perturbation i-1 and i are substracted to get the risk for the result of tenor i: riski = PVi−1 − PVi Hence, for example, the first risks are as follow:
–	risk[”1m”] = PV[0] - PV[1], where PV[0] is the parallel shift (partialRAMVega) and PV[1] = [”0m”, ”1m”]. Reverse perturbation is on [”0m”, ”1m”].
–	risk[”2m”] = PV[1] - PV[2], where PV[2] = [”1m”, ”2m”]. Hat function is on [”0m”, ”1m”, ”2m”]. Peak at ”1m”.
–	risk[”3m”] = PV[2] - PV[3], where PV[3] = [”2m”, ”3m”]. Hat function is on [”1m”, ”2m”, ”3m”]. Peak at ”2m”.
–	risk[”6m”] = PV[3] - PV[4], where PV[4] = [”3m”, ”6m”]. Hat function is on [”2m”, ”3m”, ”6m”]. Peak at ”3m”.
Hence, buckets overlap on each other, but their sum is equal to a parallel shift (definition of partialRAMVega).
User Notes:
•	Default tenors are: 1m, 2m, 3m, 6m, 9m, 1y, 2y, 3y, 4y, 5y, 7y, 10y and the default bump size h is up 1% absolute.
•	Contrary to PartialVega, the partialVegaByMaturity is not double sided (up and down), but single sided (up only, like RAMVega).
•	For N buckets, partialVegaByMaturity returns N+1 results. The last result is for the risk from the last bucket to infinity.
•	All buckets sum up to PartialRAMVega, if product maturity is smaller than the last tenor.
•	See section 2.7.6 for treatment of basket underlyings.
Implementation Notes:
•	This definition has leakage between buckets, e.g. a 15 day European will have vega attribution in both 0m-1m and 1m-2m. In general there is a trade-off between bucket leakage and the stability of the vol surface (absence of arbitrage) that results from the bump.
•	PartialVegaByMaturity results are a matrix (assets in rows, buckets in columns), so it doesn’t work yet with vectors of products, since tensor are needed.
 
Figure 2.1: Triangle-based vol shift for the 1m-3m bucket in PartialVegaByMaturity GDA definition, not available in RAM
2.7.3	PartialVolga
Partial volatility gamma definition:
For each vega-sensitive asset, PartialVolga computes   using finite differences:
	PartialVolga := 	(2.44)
where h is 1% unless otherwise stated. User Notes:
•	Absolute volatility bump factor is the same than Vega / PartialVega h = 1%.
•	Baskets: See section 2.7.6 for treatment of basket underlyings.
•	Caching: If partialVega and PV were computed before, partialVolga comes for free, as PartialVega is prodiving points +h and −h.
Implementation Notes:
•	Speed: For single underlying, PartialVolga will reuse the possibly cached results of Vega.
same as for vega.
GDA definition, not available in RAM
2.7.4	PartialVanna
Computes for each vega-sensitive asset  using finite differences:
	PartialVanna :=	 4 Spotcompo	1%
Notes:
  : Relative spot bump factor is the same as Delta, taken from the product spot bump (Table table:spotbumps)
•	h: Volatility absolute bump size is 1% (same as Vega).
•	baskets: See section 2.7.6 for treatment of basket underlyings.
GDA definition, not available in RAM
2.7.5	PVega – Hvol Volatility & Skew Risk
PVega is a specific vega and vegaSkew for Hvol by bumping the HVOL parameters directly. The returned values are in turn each HVOL parameter: Vol, Skew, Smile, PutWing, CallWing. Bump sizes are respectively:
•	Vol : +1%. This Vega results is identical to RAMVega (single abs shift of 1%)
•	Skew : -20bp
•	Smile : +10bp
•	PutWing : +10bp
•	CallWing : +10bp
User Notes:
•	PVega skew will match VegaSkew.
•	See section 2.7.6 for treatment of basket underlyings.
Implementation Notes:
•	In HVOL, the reference vol is not bumped, as it would change the boundaries (for the strike +/- 2 std dev of the reference vol) for the 3 regime functions of HVOL. The volatility shift would not be completely parallel.
GDA definition, not available in RAM
2.7.6	Vol greeks and baskets
Baskets may contain volatility surfaces which are used in addition to the vol surfaces of the basket components in computing basket volatilities. There may therefore be sensitivity to these basket vol specifications and the greeks take this into account. Depending on the greek either the basket vol, the component vols or both may be bumped according to Table 2.2.
Table 2.2: Greeks and baskets
Greek	Input	Calc	2 moment	5 strike
Vega	Basket	Components	Components	Components
PartialVega	Basketa	Components	Components	Components
VegaSkew	Basketb	Components	Basket	Components
a
Currenly problematic in ROX
b
Safe as no effect on quanto forward
2.7.7	Index spot
The Index spot is defined as:
	X	FXBasket
	IndexSpot	ComponentPrice(i) ∗NoShares(i) ∗ 
Divisor	FXStock i=1
Each component weight is defined as:
ComponentPrice NOShares(i)
Weight(i) =  
Divisor∗IndexSpot
2.8	Time-like Risks
2.8.1	Theta
PnL from moving the valuation date forward. To be precise, discrete positive shift of 1 business day is applied on the valuation date.
•	Spot dynamics (default, emulateROX=true ): The spot is discounted by the present value of the discrete and continuous dividends incurred over the shift period. In Excel, SpotFollowsDividends.
•	Spot dynamics (emulateROX=false). The spot it set to the T0 + 1 forward price. See Section 3.2. In Excel, SpotFollowsForward.
•	Rate dynamics: Yield curves are not shifted (i.e. there is no bond decay, the date-shifted product sees the ’today’ yield curve). gdaModifyCurves is used here.
•	Vol dynamics: Generally vol surfaces are date based so the date-shifted product sees the ’tomorrow’ vol surface)
•	Fixings: Any fixings on the valuation date are set to spot. Any fixings on ’tomorrow’ are not set.
•	Expiry: On expiry, theta is defaulted to zero at the ProductContainer level and overwritten at a product level.
•	Coupons: Any coupons paid between the two valuation dates are added to the future valuation of the product, so they do not impact theta. However, for some products the coupons are not reported individually, and in this case theta-smoothing due to coupons is not performed. For products that provide historical coupon information, the sum of any coupons between valuation dates is used - Swaps, Dividend Options and Dividend Swap all support this. For the following monte carlo products, the value of any coupons that pay today is used: ACR, AIO, AMX, ATR, BPO, CMA, COP, CRA, CVR, ESL, FLX, ICC, LBN, LPP, MMN, MXA, POD, RAC, RON, RTT, SFL, SWG, TRN, VRN, WOV. This is also true for MCS trades if the scripts are written using the ’PAYMENTS’ variable and do not return PV directly.
GDA Theta do not match RAM theta by the numbers.
RAM-compatible definition
2.9	Rate-like Risks
2.9.1	Rho
PnL from simultaneously bumping all yield curves by a parallel shift (absolute bump size by default is 10bp). Result is a digit.
RAM-compatible definition
2.9.2	PartialRho
PnL from bumping seperately yield curves by a parallel shift (absolute bump size by default is 10bp). Result is a vector.
GDA definition, not available in RAM
2.9.3	PartialRhoByMaturity
•	PnL from bumping by buckets one by one all yield curves.
•	By default, perturbation is a parallel shift of 10bp, but a relative bump is also possible.
•	Blips are applied to smoothly bump by buckets.
•	PartialRhoByMaturity doesn´t work for a vector of products.
•	Result is a matrix: rows are buckets (size N+1), columns are yield curves.
•	Last bucket is for the risk from last tenor to infinity (size N+1).
GDA definition, not available in RAM
2.9.4	PartialBaseRateRisk
•	PnL from bumping by buckets one by one all the index instruments inside the funding curves of the yield curve groups.
•	By default, perturbation is a parallel shift of 10bp, but a relative bump is also possible.
•	By default the buckets are delimited by the classic tenors 1d, 1m, 3m, 6m, 1y, 2y, 3y, 5y, 7y and 10y, but a bucket customization is possible.
•	Blips are applied to smoothly bump by buckets.
•	PartialBaseRateRisk doesn´t work for a vector of products.
•	Result is a matrix: rows are buckets (size N), columns are yield curves.
•	Last bucket is for the risk from last tenor to infinity (size N).
GDA definition, not available in RAM
2.9.5	PartialFundingRateRisk
•	PnL from bumping by buckets one by one all the (cross-currency basis) funding instruments inside the funding curves of the yield curve groups.
•	By default, perturbation is a parallel shift of 10bp, but a relative bump is also possible.
•	By default the buckets are delimited by the classic tenors 1d, 1m, 3m, 6m, 1y, 2y, 3y, 5y, 7y and 10y, but a bucket customization is possible.
•	Blips are applied to smoothly bump by buckets.
•	PartialFundingRateRisk doesn´t work for a vector of products.
•	Result is a matrix: rows are buckets (size N), columns are yield curves.
•	Last bucket is for the risk from last tenor to infinity (size N).
GDA definition, not available in RAM
2.9.6	PartialTenorBasisRateRisk
•	PnL from bumping by buckets one by one all the (tenor basis) extra index instruments inside the yield curve groups.
•	By default, perturbation is a parallel shift of 10bp, but a relative bump is also possible.
•	By default the buckets are delimited by the classic tenors 1m, 3m, 6m, 1y, 2y, 3y, 4y, 5y, 6y, 7y, 8y, 9y, 10y, 12y, 15y, 20y, 25y and 30y but a bucket customization is possible.
•	By default the tenors we use is a subset of the conventional 1m, 3m, 6m, 12m, 1d but it can be customized.
•	Blips are applied to smoothly bump by buckets.
•	PartialTenorBasisRateRisk doesn´t work for a vector of products.
•	Result is a matrix: rows are buckets (size M*N), columns are yield curves.
•	Last bucket is for the risk from last tenor to infinity (size M*N).
GDA definition, not available in RAM
2.9.7	PartialTenorBasisRateRiskByInst
Same as PartialTenorBasisRateRisk, just localized to a given yield curve and tenor.
GDA definition, not available in RAM
2.10	Vol Cube Risks
2.10.1	VolCubeVega
PnL from simultaneously bumping all volatilities (for all expiries and tenors) by 10bp up and down. Vol Cube is converted to normal before the bump is applied. Result is a digit.
	VolCubeVega 	(2.45)
RAM-compatible definition
2.10.2	VolCubeVegaNoTransform
PnL from simultaneously bumping all volatilities (for all expiries and tenors) by 1% up and down. No conversion is applied to the vol cube. Result is a digit.
	VolCubeVegaNoTransform 	(2.46)
GDA definition, not available in RAM
2.10.3	VolCubeVegaByExpiry
PnL from simultaneously bumping volatility for all terms expiry by expiry by 10bp up and down. No conversion is applied to the vol cube. Result is a vector with size equal to number of Vol Cube expiries.
	VolCubeVegaByExpiry 	(2.47)
GDA definition, not available in RAM
2.10.4	LNVolCubeVegaByExpiry
PnL from simultaneously bumping volatility for all terms expiry by expiry by 1% up and down. Vol Cube is converted to log normal before the bump is applied. Result is a vector with size equal to number of Vol Cube expiries.
	LNVolCubeVegaByExpiry 	(2.48)
GDA definition, not available in RAM
2.10.5	VolCubeVegaMatrix
PnL from bumping volatility for each term and expiry by 10bp up and down. Vol Cube is converted to normal before the bump is applied. Result is a matrix with number of rows equal to number of Vol Cube expiries, and number of columns equal to number of Vol Cube terms .
VolCubeVegaMatrix[iExp][jTerm] = 
GDA definition, not available in RAM
2.11	Dividend-Like Risks
2.11.1	DivDelta
DivDelta a is relative down shift of 1% on the dividend growth factor for all the dividend schedules, according to the following RAM specification.
Dividend Risk (from RAM model notes)
Here, we note that uncertainty around the level of dividends on a stock increases with time. We generally know pretty much for sure what dividends are going to be for the next year but later dividends are subject to uncertainty. This motivates the definition of dividend delta to be sensitivity of the PnL to decreasing down the dividend growth assumption by 1%. The choice of 1% is motivated by the typical daily move in the implied dividend growth rate for FTSE. To implement this in RAM, dividends in the dividend schedule whose ex-dates are up to 1 year from valuation date should remain unchanged. Dividends in the schedule with ex-dates greater than this should be multiplied by a factor (1−0.01i) where i is the number of whole years from valuation date to the ex-date. Formally, to implement this, we apply the transformation
D(t) → (1 − 0.01 ×floor(t − t0))D(t)	(2.50)
to the dividends after projection. Here, t is a dividend ex-date and t0 is the valuation date.
Paul Dixon also suggested computing the sensitivity of PnL with respect to moving all dividends by the same factor. That is,
D(t) → 0.99D(t)	(2.51)
This will permit us to estimate the effect of removing tax credits and so on and should be implemented as a separate dividend delta measure to be called ”Tax Credit Risk”.
Notes:
•	GDA uses gdaModifyDividendSchedule() to shift the growth of dividends.
•	RAM is projecting dividends upto 5Y and GDA upto 30Y.
RAM-compatible definition
2.11.2	DivRisk
DivRisk is the PNL of bumping all dividends relatively by 2% and normalizing.
PV (OrigDiv(1 + h)) − PV (OrigDiv(1 − h))
DivRisk :=  
200h
where h = 2%
User Notes:
•	DivRisk is using gdaModifyDividendSchedule() to shift relatively all the dividends.
Implementation Notes:
•	With ScenarioGenerator, the bump size can be changed to e.g. 1%. Then PartialDivRiskByMaturity sums up to DivRisk.
GDA definition, not available in RAM
2.11.3	PartialDivRiskByMaturity
PartialDivRiskByMaturity is the dividend Term Structure risk. It is a bucketed dividend exposure for each underlying. Hence, PartialDivRiskByMaturity is the PNL by bumping relatively by 1% all dividends inside each buckets e.g. 1m-3m, 3m-6m, 6m-1y, 1y-2y, 2y-3y, 3y-5y, 5y-7y, 7y-10y. The dividend risk on the 1m bucket represents a bump over the period 0m-1m.
There are 5 dividend states: Historical, Announced, Estimated, Projected, and NoDivState. Dividends marked as Historical or Announced are not bumped since they are not risky. Also proportional dividends are not bumped. User Notes:
•	Known issue: there may be a sensitivity to dividends even after the maturity of the product. If there’s sensitivity to a t-maturity vol where t falls between two vol slices at Ti and Ti+1 and Ti+1 falls after the start of the dividend bump, then because the forwards at Ti+1 will change and the interpolation between volatility slices is forward-based this will affect the volatility at t.
•	absolute and relative bump sizes can be changed with gdaScenarioGenerator().
•	There is a test spreadsheet at:
”cvsDir”/gdasirius/excel/Reports/Greeks/PartialDividendRisk.xls
•	Traders are running divRisk ROX reports at:
”cvsDir”/gdasirius/excel/Reports/Greeks/RoxPartialDivRiskByMaturity.xls
•	Result is a matrix so PartialDivRiskByMaturity doesn’t work for a vector of products.
GDA definition, not available in RAM
2.11.4	DivConvexity
DivConvexity is the sensitivity of DivRisk to 2% relative move in dividends normalized to 1%.
PV (OrigDiv(1 + h)) + PV (OrigDiv(1 − h)) − 2PV (OrigDiv)
DivConvexity :=  
10000h2
where h = 2%
GDA definition, not available in RAM
2.12	Correlation greeks
2.12.1	CegaShift – new GDA greek
1% is added to all off-diagonal coefficients of the correlation matrix (coefficients near 1 are set to 1). After this, negative eigenvalues are truncated to preserve positive definiteness. The PnL of this operation is given.
GDA definition, not available in RAM
2.12.2	CegaSqueeze – new GDA greek
All off-diagonal coefficients of the correlation matrix are transformed according to the formula
	0.99ρij + 0.01	(2.52)
and the PnL is given. After this, negative eigenvalues are truncated to preserve positive definiteness. The PnL of this operation is given.
GDA definition, not available in RAM 
2.13	Other measures
2.13.1	PV
Present value of contract.
2.13.2	PVMCError
PVMCError returns an indication of the variance (i.e. uncertainty) of the PV due to limitations of sampling size. Specifically, for Monte Carlo pricing using a pseudo random number generator, the standard error of the observations is calculated. Increasing the number of Monte Carlo paths will reduce the standard error. Note that if PV is calculated using a quasi-random number sequence such as SOBOL for improved convergence, the actual error due to the limited number of paths is expected to be much smaller than PVMCError reports. Note also that any error due to other modelling parameters, such as number of time steps per year, is not reported.
The request is implemented by most products that price with a Monte Carlo technique.
GDA definition, not available in RAM
2.13.3	ImpliedVol
For flow products (EDD, ADD, BAR) this gives the implied volatility at the strike and maturity of the product used in pricing. Note that this may differ from the naive volatility obtained from the marked vol surface as e.g. for American options it’s adjusted in the presence of dividends. See http://gelpweb.worldnet.ml.com/elp/reference/models/DiscreteDividend1.pdf for more details.
RAM-compatible definition
2.13.4	ExpectedDuration
Estimation of the duration of a product, ie it is cash weighted average time to receiving all future cashflows. It is implemented by computing a new value PV’ after shifting up the discounting curve by 10 bps while holding the curve for growth unchanged (so that future cashflows remain unchanged). The duration calculation for the product is then:
	 	(2.53)
where PV is the base value.
GDA definition, not available in RAM
Known issues. This is not yet implemented for products which have FX components.
2.13.5	ExpectedLife
ExpectedLife is the risk neutral probability weighted terminating time of a product, typically defined for those products with early termination features such as calls (mandatory or discretionary) or puts. In other words, it is the summation of all terminating time multiplied by the risk neutral probability of realizing that termination. It is computed by an auxiliary payoff, solved along side with PV calculation by setting the auxiliary payoff to be the time of the termination (undiscounted). It is currently implemented for the following products: ADD, CVT/CVO, CAN, CMA and WOV. The value of this field is a double representing number of years in the business calendar.
Please be advised that this value alone is not sufficient to determine the early termination for a product. This value is just one indicator that can be used in the process of early termination decision making.
GDA definition, not available in RAM
2.14	Model-specific Greeks
2.14.1	DebtDelta
Only for debt instruments (e.g. SWO, IRF, BND). Returns exposures to all yield curve instruments.
Rationale. Some products embed Ocean functors (e.g. an Equity swap may contain interest rate legs which are modelled by Ocean). This request provides a way of accessing any additional functonality that Ocean provides (such as analytic sensitivity to underlying yield curve instruments).
GDA definition, not available in RAM
2.14.2	FwdSkewByMaturity
FwdSkewByMaturity is for Stochastic Beta and Local Beta model only.
Four values are returned, which correspond to a skew shift on the asymptotic vol surface of 1% for these 4 maturities of 1m, 3m, 6m, and 12m. The asymptotic skew shift is defined as
	 	(2.54)
where h = 1% and K is the cash strike and t is the time from the valuation date to the Tenor
date in Act/365. User Notes:
•	For 90/100 and tenor of 1Y, a 10bp bump is applied to the asymptotic skew.
•	Usage. This greek came from Sirius 1 and is solely used by Risk Management for the asymptotic skew risk.
Implementation Notes:
•	Only the skew is shifted. No bump is applied to the ATM vol term structure, as log(KF ) ≡ 0.
•
GDA definition, not available in RAM
2.14.3	VolVolBetaByMaturity
VolVolBetaBy Maturity is for Local Beta model only.
Four values are returned, which correspond to an absolute bump up of 1% on the marked vol of the vol for these 4 maturities of 1m, 3m, 6m, and 12m. For example, if the 1m volvol is marked at 12%, then the shifted volvol is 13%.
GDA definition, not available in RAM
2.14.4	VIXVol-like Risks
The three greeks, VIXVegaVol, VIXVegaSkew, and VIXVegaSmile, describe the risks with respect to the volatility of volatility measured from the listed VIX options market. They are available for all products booked on the GDAVolIndex model. This currently includes VSF, VOP, and VXX. These greeks corresponds to an absolute bump of of 1% on the associated VolIndex model parameter across all maturities. VIXVegaVol corresponds to the VolVol, VIXVegaSkew corresponds to the VolSkew, and VIXVegaSmile corresponds to the VolFrac parameter.
GDA definition, not available in RAM
2.14.5	ConvexityAdjustmentGreek
This specific Greek describes the risk with respect to the ConvexityAdjustment parameter of LogNormal model for VOP product. It corresponds to an absolute bump up and down centered formula for an 10bps shift.
PV(ConvexityAdjustment + h) −PV(ConvexityAdjustment−h)
ConvAdjGreek =	 	(2.55) 2 ∗ 100 ∗h
where h = 0.001
GDA definition, not available in RAM
2.15	Forward Greeks
GDA provides support for forward greeks and forward valuation using the functor GDAModifyProduct. This takes a date or tenor for the new valuation date and returns a product functor which will then respond to any greek request on the new valuation date.
The logic for constructing the forward market data and fixings is the same as that for theta.
GDA definition, not available in RAM
2.16	FXGreeks
2.16.1	FXPartialDelta
The FXPartialDelta Greeks is a 20bps relative bump of every USD based FX spots. The results are always expressed in Shares, inline with equity partial delta convention.
	 	(2.56)
The product could potentially include an fx or it reverse, USD based or non USD based, but the Greek is always reported according to 1 XXX in USD, to each currency used in the pricing, which makes it simpler to aggregate results across products.
There is an extra risk related to the PNL calculation convention, as we report the PNL in USD . For non USD positions, the PL is market a month end in dollars, and keeps carrying some fx risks related to that mark.This risk is not handled by the analytic, as it is not part of the product valuation.
To calculate the FX delta on an Calc index, all FX currencies of the components contributing to the spot of the index should be considered as being part of the fx risk of the index positions.
2.16.2	FXPartialGamma
Similarly to the the FXPartialDelta, the FXPartialGamma is a 20bps bump of USD based FX spots, which is also reported in Shares, according to the formula below.
	 	(2.57)
2.16.3	FXPartialVega
The FXPartialVega Greeks is implemented as special Greek, and therefore is not an accessible request on the product directly. It is defined similarly to the PartialRAMVega for equities, as a one sided absolute bump of every FX volatility used by the product, either for quanto or composite underlings, or fx underlings.
	 1%	(2.58)
There is also a bucketed version of the Greek, which uses a similar bumping approach to the equity super blip one, where every bucket i result will correspond to the difference in pv of the two scenarios [i : ∞[ and [i + 1 : ∞[, where the last bucket results n would simply correspond to the scenario [n : ∞[
Default tenors are: 0m,1m,2m,3m,6m,9m,1y,2y,3y,4y,5y,7y,10y and the default bump size h is up 1% for both versions of the Greek ( parallel and bucketed). this parameters could be customized for specific requirements ( change of the bump size, the tenors, and the bump type).
GDA definition, not available in RAM
Chapter 3
ScenarioGenerator
3.1	Introduction
The scenario generator can help to change the behaviour of perturbation. It has to be defined gdaScenarioGenerator() and then curried into the product to change greeks behaviour.
3.2	Emulate ROX mode
Various risk engine behaviours (e.g. spot divisors, theta behaviour) are controlled by the flag emulateROX . Applications (in the ScenarioGenerator) can set this to true in order to recover as closely as possible the existing RAM/ROX/Appserver definitions of greeks. If set to false alternative definitions are used which aim to provide more consistency across products or incorporate new features (as described in this document).
3.3	Intrinsic on Expiry
For EDD & ADD, applications may set a flag intrinsic on  expiry which affects the value of greeks on the expiry date of flow products as follows. If intrinsic on expiry =
•	true : All greeks and PV are taken at the instant of payoff, i.e. they assume their intrinsic values (defaulted in ScenarioGenerator).
•	false : All greeks and PV are computed 1 calendar day previous to the expiry date. If discrete dividends are paid on the expiry date they are added to the asset spot.
3.4	Parameters
to be continued... Explain emulate ROX, ROX return zero, units, use quant greeks, spot time bump meth
...
Chapter 4
ROX
4.1	Expand To Leaves
In ROX, for multi-underlying products, plain greeks (e.g. delta, gamma, vega, ...) are all zero. Actually, to get the partial greeks, the option ’expand greeks to leaves’ must be enabled. This is confusing when comparing values between spreadsheet and ROX, as the emulate ROX mode is different.
4.2	Scenario Usage
to be continued ...
give some example of the syntax to bump ALL EQUITIES or ALL CURRENCIES and by buckets.
4.3	GDA Display Object
GDA display Object is a Rox Tool for calculation of special Greeks/Scenario. It has the benefit of allowing the user to define its own settings for risk/scenario evaluation The interface has the following inputs:
•	Attribute : The name of the scenario/greek , the optional key word ”addPerturbationParams”, and the optional keyword ”setcustomunderlyings”
•	Attribute Params : The list of all pertubation params for the scenario.
If ”setcustomunderlying” has been defined, a list of undelying shall be specified as well. The scenario/Greek will be applied to these underlyings only.
•	Column Names : an arbitrary string list of ”name1,name2,...nameN” , where N is the number of column expected as the result of the
Below we describe each GDA display objects in RoX
4.3.1	Collateralspreadsensitivity
The Collateralspreadsensitivity calculates the risk of cross currency and BAC/MER/BANA credit spread for collateralised treasury notes. The inputs of the Greek are:
•	Attribute : collateralspreadsensitivity
•	Attribute Params:
–	BumpSize : Size of the blip
–	TenorList : A list of tenors to be bliped e.g. 1M,2M,3M,4M.
If no TenorList is defined, the following will be used :
1W,2W,1M,3M,6M,9M,1Y,2Y,3Y,4Y,5Y,6Y,7Y,8Y,9Y,10Y,11Y,12Y,14Y,15Y
–	SpreadIDList : The collateral spread ID to be bumped, as an example USD.3M.BAC.3M for BAC credit spread or GBP.3M.USD.3M for GBP vs USD cross currency spread
–	BumpType : type of bump, abs or prop ( absolute or proporrtional)
Collateralspreadsensitivity will be calculate as of below equation:
	PV (CS) − PV (CS + ∆CS(t1,t2,t3))	(4.1)
Where t1,t2,t3 are the TenorList. ∆CS(t1,t2,t3) is the blip for the period of t1,t2,t3 by amount of BumpSize. Please note that the specific SpreadIDList will be bliped.
GDA definition, not available in RAM
to be continued ...
Show how to use the new GDA greeks in ROX e.g. partialVegaByMaturity
4.4	Delta Val.
Delta Val. in ROX is computed as :
DeltaVal = Delta∗Under.Price∗FXPrice∗Position
4.5	Single Underlying / Multi Underlyings models in ROX
Table 4.1: ROX single / Multi underlyings mode
Product	isROXMultiUDLProduct
MCS	True
Cash	False
DSP	True
FWD	False
FND	False
Funds	True
LBD	True
Position	True/False
ProductContainerBase	False
ProductMultiBase	True
	Unknown Product	False
4.6	Greeks Output Format
•	Scalar Greeks: 1 value
•	Partial Greeks: vertical greeks: lines are for the uderlyings
•	Matrix Greeks: Matrices: rows for underlyings and columns for tenors/udl.
Chapter 5
Source Code Information
5.1	Class Hierarchy
To be filled ...
• Explain the different products : ProductSingle, ...
5.2	Key Methods Explained
To be filled ...
5.2.1	(
Underlyings selection)
•	getRootUnderlyings()
•	getUnderlyings()
•	getVegaAssets() : if the basket is calc, it will be broken down to its components. If the basket is input vol, then the basket level is returned. getUnderlyings() is different than getUnderlyings(udlList).
5.2.2	(
DeltaGammaZero())
5.3	Classic Framework of a Greek
•	Get the Underlyings e.g. getRootUnderlyings(), getUnderlyings(), getVegaAssets()
•	Compute the greek by calling ScenarioGenerator and then check for consistency.
•	Get the PV of the product
•	Return an HDElement to display the results
5.4	Blips and SuperBlips
To be continued ...
Chapter 6
Future
6.1	Short Comings
products.
6.2	List of Bugs
•	ExpectedDuration : doesn’t work for FX.
•	Theta : better reconcile Theta between RAM and GDA
6.3	List of Improvements
•	Native Interface : Minimize the use of functor interfaces (i.e. high cost) and instead use the native interface from other quant groups code.
•	Get sensitivity to ORC parameters for an ORC volatility surface
6.4	List of New Developments
• PartialVegaByMaturityByStrike
•
 
 
 
 
6.10	ChangeLog
$Log: riskengine.tex,v $
Revision 1.98 2013/01/23 02:44:19 ASIA\NBKY6EB
Add special rates Greeks to the documentation, at Fouzia’s demand.
Revision 1.97 2012/11/06 13:58:51 NBKACIH
[ELPQUANT-3398] update risk engine doc
Revision 1.96 2012/10/16 17:22:46 CORP\NBK588V
Updated cut-off descitprion for envelope vega
Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.95 2012/08/31 11:05:58 xnguyen update riskengine with ConvexityAdjustmentGreek
Revision 1.94 2012/08/31 10:39:53 xnguyen update riskengine with ConvexityAdjustmentGreek
Revision 1.93 2012/05/10 13:43:10 CORP\NBK588V
[ELPQUANT-3009] Added missing 1% in VegaEnvelopeUp and VegaEnvelopeDown Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.92 2012/05/09 16:53:30 NBKXWIB
[ELPQUANT-3007] Document VegaEnvelopeUp and VegaEnvelopeDown
Revision 1.91 2012/05/09 14:10:13 NBKXWIB
[ELPQUANT-3007] Document VegaEnvelopeUp and VegaEnvelopeDown
Revision 1.90 2012/05/09 09:07:41 NBKMVCE
[ELPQUANT-3024] : Roll back risk engine defintions for div Greeks
Revision 1.89 2012/02/10 17:20:18 NBK3KQK
Added Collateral Spread Sensitivity documentation
Revision 1.88 2012/01/23 19:15:00 NBKMVCE
[ELPQUANT-2791] : change the bais bump to 10bps
Revision 1.87 2011/10/28 19:49:01 CORP\NBK588V
[ELPQUANT-2595] Updated description of new vol bump size for envelope vega risks.
Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.86 2011/10/26 11:48:46 CORP\NBKUEB2 updates from Faysal
Revision 1.84 2011/05/06 15:23:12 AMRS\cluo
Added VIX related greeks to the document [ELPQUANT-2268]
Revision 1.83 2011/02/28 19:12:29 CORP\NBK588V
[ELPQUANT-2015] Updated descriptions of some vega-like greeks to account for the possiblity that vol different than 1%
Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.82 2011/02/25 16:09:39 delargre modification of bump sizes
Revision 1.81 2010/12/17 16:52:39 CORP\NBK588V
[ELPQUANT-2015] Updated definitions of VegaEnvelope, VegaConvexity and EnvVegaConvexity.
Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.80 2010/09/21 13:08:05 elamfou remove the old envvega definition.
Revision 1.79 2010/09/14 08:23:50 ouahbsaa clarify definitions of deltaswim and deltafixed, and add delta skew definitions.
Revision 1.78 2010/07/26 21:06:57 CORP\NBK588V
[ELPQUANT-1501] Added VegaEnvelope exceptions
Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.77 2010/07/26 19:28:26 CORP\NBK588V
[ELPQUANT-1501] Fixed typo in VegaEnvelopeUp5/Down5. Added more details in GDAEnvelopeVega Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.76 2010/07/26 15:48:04 CORP\NBK588V
[ELPQUANT-1501] Updated GDAVegaEnvelope description
Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.75 2010/05/27 13:45:48 CORP\NBK588V
[ELPQUANT-1501] Updated VegaEnvelopeUp5 and VegaEnvelopeDown5. Added VegaUp5, VegaDown5, VegaConvexi Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.74 2010/05/11 22:15:31 AMRS\jaluo Added a warning for expected life.
Revision 1.73 2010/05/11 21:59:55 CORP\NBK588V
[ELPQUANT-1501] Added GDAVegaEnvelopeUp5 and GDAVegaEnvelopeDown5 Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support:
http://march-hare.com/cvsnt/
Revision 1.72 2010/05/11 21:33:49 AMRS\jaluo Added expected life.
Revision 1.71 2010/05/11 20:22:18 AMRS\cluo
Fix latex compilation error
Revision 1.70 2010/04/15 15:33:35 CORP\NBK588V
[ELPQUANT-1459] Added DivConvexity description
Committed on the Free edition of March Hare Software CVSNT Server.
Upgrade to CVS Suite for more features and support: http://march-hare.com/cvsnt/
Revision 1.69 2010/02/25 17:44:47 seeric
Update description of theta for new weekend bump (3 days not 1 day) and to describe coupon smoothing
Revision 1.68 2010/01/04 23:37:54 AMRS\cluo
Update to include VSF delta bump size [ELPQUANT-1159]
Revision 1.67 2009/11/04 14:37:46 xnguyen
FwdSkewByMaturity is defined the same way as Stochastic Beta
Revision 1.66 2009/11/04 14:28:05 xnguyen
update riskengine doc with VolVolBetaByMaturity definition
Revision 1.65 2009/06/29 14:05:34 elamfou remove -1 from HVOL vega skew definition
Revision 1.64 2009/06/25 10:24:26 elamfou update vegaskew definition for HVOL/ORC.
Revision 1.63 2009/06/05 15:45:14 elamfou update for Jack, fix figure.
Revision 1.62 2009/06/05 14:56:19 AMRS\jaluo
Changed FLX spot bump size form 0.001 to 0.01 to correctly reflect what’s in the code.
Revision 1.61 2009/01/22 12:27:25 baldimic amend definition of squeeze transformation in CegaSqueeze
Revision 1.60 2008/12/04 09:13:10 AJA\stefiun
Fix bug in description on VegaSkew (thanks to Nicolas for pointing out).
Revision 1.59 2008/11/03 14:09:53 imbsxav correct a typo
Revision 1.58 2008/10/08 10:12:11 imbsxav more on pvega,
Intraday and voldecay
Revision 1.57 2008/09/05 16:47:03 imbsxav Added Index spot
Revision 1.56 2008/09/05 11:20:14 imbsxav
RiskEngine document:
*	small changes here and there
*	Added the definition of SkewRisk and SkewRiskByMaturity
Revision 1.55 2008/08/27 15:39:01 imbsxav More information on Pvega for HVOL
Revision 1.54 2008/08/26 18:09:44 imbsxav more on Delta Decay T+n
Revision 1.53 2008/08/07 11:18:33 imbsxav info on some missing greeks
Revision 1.52 2008/08/06 14:37:03 imbsxav more explanations on partialVegaByMaturity
Revision 1.51 2008/07/10 18:02:46 imbsxav added RAMVega and partialRAMVega
Revision 1.50 2008/07/02 08:56:20 imbsxav More on PartialGamma
Revision 1.49 2008/06/05 19:45:37 imbsxav Reorganisation of the chapters
Revision 1.48 2008/05/30 18:46:03 imbsxav
List greeks not working with vector of products
Revision 1.47 2008/05/30 18:43:19 imbsxav
List greeks not working with vector of products
Revision 1.46 2008/05/29 11:03:44 imbsxav
more details on delta/partial delta on products with composite assets
Revision 1.45 2008/05/28 18:35:09 imbsxav Tidy up of Delta and Gamma5 sections
Revision 1.44 2008/05/19 17:29:00 imbsxav
Added definition of DivRisk and RAMVegaEnvelope
Revision 1.43 2008/05/02 16:02:17 AMRS\skuzniar
Updated document to reflect latest change to ParallelGamma
Revision 1.42 2008/05/02 10:46:35 imbsxav
Some modifications further to a meeting with Brian Coffey.
Also added more details on:
*	Notations
*	DeltaIntraday
*	DeltaFixing
*	Crossgamma (New Definition)
*	PartialRho
*	PartialRhoByMaturity
*	VegaSkew
Also added a section on :
*	ScenarioGenerator* ROX Scenarios
Revision 1.41 2008/04/09 10:22:12 leslimat
Update vegaenvelope risk engine doc
Revision 1.40 2008/04/03 13:58:59 imbsxav Version with Scotty’s changes
Revision 1.38 2008/04/01 13:05:23 imbsxav added some more information and definitions
Revision 1.37 2008/03/27 17:24:06 imbsxav remove the HTML package
Revision 1.36 2008/03/13 12:01:16 AJA\stefiun More implementation details for VegaSkew.
Revision 1.35 2008/03/05 15:35:55 scottjam typo on parallelgamma5
Revision 1.34 2008/03/05 14:56:45 scottjam incorporate ram notes on vegaskew
Revision 1.33 2008/03/05 14:37:26 scottjam use dividend risk description from RAM model notes
Revision 1.32 2008/03/05 14:21:32 scottjam from Fouzia: PDP bump size determined on grid
Revision 1.31 2008/03/04 18:26:54 scottjam tidy
Revision 1.30 2008/03/04 17:12:45 scottjam more emulateROX behaviour
Revision 1.29 2008/03/04 16:10:26 scottjam
update vegaskew and baskets. start descriptions of emulaterox
Revision 1.28 2008/03/03 15:23:09 scottjam move bucketed vega figure
Revision 1.27 2008/03/03 15:19:46 scottjam
greeks docs: reordering, something about baskets, better crossgamma doc
Revision 1.26 2008/02/14 14:31:32 AJA\stefiun
Update names and bump sizes for some Monte Carlo payoffs.
Revision 1.25 2008/01/17 12:12:40 scottjam paragraph on PVMCError from Richard
Revision 1.24 2008/01/17 11:20:03 scottjam changes from Dmitrys suggestions. to do: links on crossreferences, check all gamma denoms Revision 1.23 2008/01/16 13:38:17 scottjam stuff to generate website from risk doc
Revision 1.22 2008/01/09 15:55:56 scottjam more greek definition text
Revision 1.21 2008/01/09 14:10:55 scottjam more greek definition text
Revision 1.20 2008/01/09 13:33:04 scottjam more greek definition text
Revision 1.19 2008/01/09 13:05:04 imbsxav fix some merge problems
Revision 1.18 2008/01/09 12:49:04 imbsxav more greeks definition in text
Revision 1.17 2008/01/09 11:44:50 scottjam more greek definition text
Revision 1.16 2008/01/09 11:42:37 scottjam more greek definition text
Revision 1.15 2008/01/08 20:02:18 scottjam more greek definition text
Revision 1.14 2008/01/08 19:21:38 scottjam doc layout for all the greeks together
Revision 1.13 2008/01/08 18:26:34 imbsxav start expanding greek definitions
Revision 1.12 2007/11/20 14:58:03 scottjam fix rho defn to agree with live
Revision 1.11 2007/03/19 17:36:55 scottjam gamma normalization change
Revision 1.10 2007/03/13 10:21:01 scottjam symmetric vegas, formatting
Revision 1.9 2007/02/28 20:51:13 scottjam parametric vol risk definitions. denominator off volga
Revision 1.8 2007/02/26 19:57:42 scottjam cvs log at end
Revision 1.7 2007/02/26 19:49:23 scottjam misc changes with Steve Chen.
