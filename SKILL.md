---
title: Smart Whale Hunter
description: |
  AI-powered smart money tracking and copy-trading intelligence system. 
  Monitor whale wallet movements, analyze on-chain signals, detect accumulation/distribution patterns, 
  and generate actionable trading alerts with built-in risk management.
  
  Use this skill when users want to:
  - Track whale/smart money movements
  - Discover early accumulation signals before price pumps
  - Get copy-trading recommendations based on successful wallets
  - Analyze on-chain metrics for trading decisions
  - Set up whale movement alerts
  - Identify potential rug pulls or exit signals
  
  Combines Binance Web3 Address PnL Rank, Smart Money Inflow, Token Rank APIs with 
  on-chain analysis and AI-powered market sentiment evaluation.

metadata:
  author: zyy010929
  version: "1.0.0"
  category: trading-intelligence
  tags:
    - smart-money
    - whale-tracking
    - copy-trading
    - on-chain-analysis
    - risk-management
    - alpha-discovery
  
  apis:
    - name: Address PnL Rank
      endpoint: /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/address/pnl/rank
      description: Top trader PnL leaderboard for discovering profitable wallets
    
    - name: Smart Money Inflow Rank
      endpoint: /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/smart/money/inflow/rank
      description: Tokens ranked by smart money buying activity
    
    - name: Unified Token Rank
      endpoint: /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/unified/rank/list
      description: Trending, top search, alpha tokens with filters
    
    - name: Token Detail
      endpoint: /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/detail
      description: Detailed token metrics and holder analysis

license: MIT
---

# Smart Whale Hunter 🐋

> "Follow the smart money, not the crowd"

## Overview

Smart Whale Hunter is an AI-powered trading intelligence system that tracks successful whale wallets, analyzes their trading patterns, and generates actionable copy-trading signals with built-in risk management.

### Why This Skill is Revolutionary

1. **Intelligent Whale Discovery**: Uses AI to rank wallets not just by PnL, but by consistency, risk-adjusted returns, and trading behavior
2. **Early Signal Detection**: Identifies accumulation phases before price movements
3. **Smart Copy-Trading**: Recommends position sizing based on whale conviction levels
4. **Risk-First Approach**: Built-in position sizing, stop-loss, and portfolio heat monitoring

## Core Features

### 🎯 1. Whale Discovery Engine

**Find the Most Successful Wallets**

```http
GET https://web3.binance.com/bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/address/pnl/rank
```

AI analyzes:
- Win rate consistency (not just total PnL)
- Sharpe ratio of trades
- Portfolio concentration vs diversification
- Average holding period
- Drawdown recovery speed

### 💰 2. Smart Money Flow Tracker

**Track Where Smart Money is Going**

```http
POST https://web3.binance.com/bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/smart/money/inflow/rank
Content-Type: application/json

{
  "chainId": "56",
  "period": 50,
  "page": 1,
  "pageSize": 50
}
```

Detects:
- Sudden inflow spikes (early accumulation)
- Sustained buying pressure
- Smart money vs retail divergence
- Cross-chain capital flows

### 📊 3. Alpha Signal Generator

**Generate Trading Signals with Confidence Scores**

Signal Components:
- **Whale Consensus**: How many top wallets are buying
- **Conviction Level**: Average position size increase
- **Timing Score**: Historical accuracy of similar patterns
- **Risk Score**: Volatility and liquidity assessment

Signal Format:
```json
{
  "signal": "BUY",
  "token": "0x...",
  "confidence": 0.87,
  "whale_consensus": 8,
  "conviction": "HIGH",
  "risk_level": "MEDIUM",
  "recommended_position": "2%",
  "stop_loss": "-8%",
  "targets": ["+15%", "+30%", "+50%"]
}
```

### 🛡️ 4. Risk Management System

**Built-in Portfolio Protection**

- Kelly Criterion position sizing
- Maximum portfolio heat limit (20% at risk)
- Automatic stop-loss recommendations
- Correlation analysis (avoid over-concentration)
- Drawdown protection rules

## Use Cases

### Use Case 1: Discover Alpha Wallets

**Goal**: Find consistently profitable wallets to follow

```
User: "Find me the best performing wallets on BSC this month"

AI Action:
1. Query Address PnL Rank API
2. Filter by: win_rate > 60%, trades > 10, avg_hold > 1d
3. Rank by: Sharpe ratio, consistency score
4. Return top 10 wallets with analysis
```

**Example Response**:
```
🐋 Top Alpha Wallets (BSC, Last 30 Days)

#1 0x7a3f...8e2d
   PnL: +245% | Win Rate: 73% | Sharpe: 2.1
   Style: Swing trader, avg hold 3.2 days
   Specialty: DeFi tokens, early entry
   Risk: Medium | Follow Confidence: ⭐⭐⭐⭐⭐

#2 0x9b1c...4f5a  
   PnL: +189% | Win Rate: 68% | Sharpe: 1.8
   Style: Momentum trading
   Specialty: Meme coins, quick exits
   Risk: High | Follow Confidence: ⭐⭐⭐⭐
```

### Use Case 2: Early Accumulation Detection

**Goal**: Spot tokens being accumulated by smart money

```
User: "What tokens are whales buying right now?"

AI Action:
1. Query Smart Money Inflow Rank
2. Cross-reference with social sentiment
3. Analyze on-chain holder concentration
4. Generate BUY/NEUTRAL/WAIT signals
```

### Use Case 3: Copy-Trade Signal Generation

**Goal**: Get copy-trading recommendations

```
User: "Should I copy this wallet: 0x1234...?"

AI Action:
1. Analyze wallet's historical performance
2. Check current portfolio
3. Evaluate risk level vs user's profile
4. Generate position sizing recommendation
5. Provide entry/stop/target levels
```

**Example Output**:
```
📊 Copy-Trade Analysis: 0x1234...

Portfolio Match: 85% compatible with your risk profile

Current Positions (High Conviction):
• CAKE: 15% allocation | Entry: $2.1 (whale avg)
• BNX: 8% allocation | Entry: $45 (whale avg)

RECOMMENDATION: CAN COPY ✅

Suggested Allocation:
• CAKE: 3% of your portfolio
• BNX: 2% of your portfolio

Stop Loss: -10% from whale avg entry
Take Profit: Follow whale exits (alert set)

⚠️ Risk: Whale holds 12 positions, consider max 5 for safety
```

### Use Case 4: Rug Pull Detection

**Goal**: Identify potential exit signals

```
User: "Is this token safe? 0xabcd..."

AI Action:
1. Check creator wallet history
2. Analyze holder concentration
3. Look for unlock schedules
4. Monitor large holder movements
5. Generate safety score
```

## API Integration Guide

### API 1: Address PnL Rank

**Endpoint**: `GET /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/address/pnl/rank`

**Key Parameters**:
- `chainId`: 56 (BSC), 8453 (Base), CT_501 (Solana)
- `period`: Time range for ranking
- `page`: Pagination

**Response Fields**:
```json
{
  "address": "0x...",
  "pnl": 245.5,
  "pnlChange": 12.3,
  "winRate": 73.2,
  "tradeCount": 45,
  "avgHoldTime": "3.2d",
  "largestWin": 520,
  "largestLoss": -85
}
```

### API 2: Smart Money Inflow

**Endpoint**: `POST /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/pulse/smart/money/inflow/rank`

**Discover tokens with highest smart money inflow**:
```json
{
  "chainId": "56",
  "period": 50,  // 24h
  "sortBy": 1,   // By inflow
  "pageSize": 20
}
```

### API 3: Token Detail Analysis

**Endpoint**: `GET /bapi/defi/v1/public/wallet-direct/buw/wallet/market/token/detail`

**Analyze specific token**:
```
?chainId=56&contractAddress=0x...&address=0x...&period=50
```

**Returns**:
- Holder distribution
- Smart money concentration
- Buy/Sell ratio
- Recent large transactions

## Advanced Strategies

### Strategy 1: The "Whale Consensus" Play

**When**: 5+ top decile whales are buying the same token

**Signal Strength**: ⭐⭐⭐⭐⭐

**Action**:
1. Wait for 2-3 confirmations
2. Enter with 2-3% position
3. Stop loss: -10%
4. Take profit: +20%, +40%

### Strategy 2: "Smart Money Divergence"

**When**: Price flat but smart money inflow increasing

**Signal**: Early accumulation phase

**Action**:
1. Small position (1-2%)
2. Scale in if continues
3. High conviction = scale aggressively

### Strategy 3: "Exit Velocity"

**When**: Top whales reducing positions by >30%

**Signal**: Distribution phase

**Action**:
1. Reduce position by 50%
2. Set tight stop loss
3. Don't add new positions

## Risk Management Rules

### Mandatory Checks Before Any Trade

1. **Portfolio Heat**: Never have >20% at risk
2. **Position Size**: Max 5% per single token
3. **Correlation**: Avoid correlated positions
4. **Liquidity**: Ensure >$100k daily volume
5. **Stop Loss**: Always set before entry

### Whale Quality Score

Rate wallets before copying:

| Metric | Weight | Calculation |
|--------|--------|-------------|
| Consistency | 30% | Win rate consistency over time |
| Sharpe Ratio | 25% | Risk-adjusted returns |
| Sample Size | 20% | Minimum 20 trades |
| Recency | 15% | Performance in last 30 days |
| Drawdown | 10% | Max drawdown <30% |

**Minimum Score to Follow**: 70/100

## Best Practices

### Do's ✅
- Diversify across 5-10 different whales
- Start with paper trading (virtual money)
- Set up alerts rather than auto-trading
- Review weekly and adjust following list
- Keep whale identities private (privacy)

### Don'ts ❌
- Don't blindly copy without understanding the token
- Don't allocate >30% to whale copying
- Don't chase pumps that already happened
- Don't ignore the risk management system
- Don't share alpha wallets publicly (they'll change wallets)

## Examples

### Example 1: Full Whale Discovery Flow

```
👤 User: "Find me profitable wallets on BSC that trade DeFi tokens"

🤖 AI Action:
1. Query Address PnL Rank (chainId=56, filter DeFi)
2. Analyze top 20 wallets
3. Filter: win_rate > 65%, avg_hold > 2d
4. Rank by consistency

📊 Result:
Found 5 high-quality wallets:

#1 🥇 0xAlpha...DeFi
   Focus: PancakeSwap ecosystem
   Last 30d: +312% | Win rate: 78%
   Current holdings: CAKE, BNX, Alpaca
   
   RECENT ACTIVITY (last 48h):
   🟢 Bought: CAKE $50k (strong signal)
   🟡 Watching: BNX (not adding more)
   🔴 Sold: XVS (took profits)
   
   COPY RECOMMENDATION: ⭐⭐⭐⭐⭐
   Suggested allocation: 3% to CAKE position
   Entry: Current price or dips to $2.8
```

### Example 2: Token Safety Check

```
👤 User: "Is 0xNewToken... safe to buy?"

🔍 Analysis:
✅ Creator wallet: No previous rugs
✅ Holder concentration: Fair distribution
⚠️ Liquidity: $200k (low but acceptable)
✅ Smart money: 3 whales accumulating
✅ Contract: No mint function, verified

🛡️ SAFETY SCORE: 78/100

RISK LEVEL: MEDIUM

RECOMMENDATION: Proceed with caution
Max position: 2%
Stop loss: Set at -15%

Watch for:
- Large holder exits (>5% of supply)
- Liquidity removal
- Unlock schedules
```

## Troubleshooting

### "No data for this chain"
- Try different chainId (56, 8453, CT_501)
- Some chains have limited data availability

### "Wallet shows 0 PnL"
- Wallet may be new (<30 days)
- Or trades on unsupported DEXs
- Check token contract address is correct

### "Signals seem delayed"
- On-chain data has 5-15 min delay
- Use for swing trading, not scalping
- Combine with real-time price feeds

## Conclusion

Smart Whale Hunter transforms raw on-chain data into actionable trading intelligence. By combining Binance's powerful APIs with AI-driven risk management, it gives traders a systematic approach to following smart money.

**Remember**: Past performance doesn't guarantee future results. Always do your own research and never risk more than you can afford to lose.

---

*Built with ❤️ for the Binance Skills Hub*
*Empowering traders through intelligent automation*
