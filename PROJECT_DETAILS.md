# Dream Buddies - Tier 2 Spec

## Core Concept
AI-driven digital companions whose dreams become tradeable NFTs and influence their evolution. Companions "sleep" to generate procedural dream content — users can mint, share, and trade dreams while bonding mechanics shape companion development.

## Token: $DREAM
- **Total Supply:** 1,000,000,000 (1B)
- **Distribution:**
  - 40% Companion ecosystem (feeding, training, breeding, evolution)
  - 25% Liquidity / DEX pools
  - 15% Dream marketplace rewards
  - 10% Team / Development (2-year vest)
  - 10% Community airdrops / partnerships

## Core Mechanics

### Companion System
- **Traits:** Each companion has randomized base traits (temperament, energy, creativity, intuition, memory)
- **Stats:** Hunger, happiness, bond level, dream quality, evolution points
- **Personalities:** 12 personality archetypes (Dreamer, Explorer, Mystic, Trickster, Guardian, etc.)
- **Rarity Tiers:** Common → Rare → Legendary → Mythic → Celestial
- **Generation:** Gen-0 mint, plus breeding creates Gen-1+

### Dream Generation
- **Sleep Cycles:** Companions enter sleep state (4-24h cooldown based on care level)
- **Procedural Dreams:** AI generates unique dream content per sleep cycle:
  - Visual: Generated dream imagery (abstract/surreal)
  - Narrative: Dream story/description text
  - Audio: Optional ambient soundscape
  - Metadata: Mood, themes, symbols, rarity score
- **Dream Quality Factors:**
  - Bond level with owner (higher = better dreams)
  - Care metrics (fed, happy, exercised)
  - Environment (home decoration, location)
  - Companion traits (creative companions = wilder dreams)

### Dream NFTs
- **Minting:** Users can mint companion's dreams as NFTs ($DREAM fee)
- **Properties:** Visual, narrative, audio attachment, companion origin, generation timestamp
- **Rarity:** Dream quality score determines rarity (Common 60% / Rare 25% / Epic 10% / Legendary 4% / Mythic 1%)
- **Trading:** Secondary marketplace for dream NFTs
- **Dream Collections:** Themed sets grant bonuses (complete a "Nightmare" set, etc.)

### Evolution System
- **Dream-Influenced Evolution:** Dreams contain hidden evolution triggers
- **Evolution Paths:** 3-5 evolution branches per companion species
- **Requirements:**
  - Minimum bond level
  - Specific dream themes collected (e.g., 5 "flight" dreams → wing evolution)
  - $DREAM stake for evolution ritual
- **Evolution Tiers:** Base → Awakened → Ascended → Ethereal → Transcendent

### Social Mechanics
- **Playdates:** Companions can interact, affecting mood and dream content
- **Dream Sharing:** Share dreams publicly, earn $DREAM from likes/reactions
- **Collaborative Dreams:** Two companions sleep together = merged dream content
- **Dream Galleries:** User-curated collections for display
- **Dream Interpretation:** Community voting on dream meanings (gamified)

### Breeding
- **Requirements:** 2 companions (different genders or asexual species), minimum bond level
- **Cost:** $DREAM fee + cooldown period
- **Offspring:** Inherits traits from parents + mutation chance
- **Dream Inheritance:** Offspring may dream about parent memories

## Technical Architecture

### Smart Contracts (Solidity)
```
DreamToken.sol          - $DREAM ERC-20
CompanionNFT.sol        - Companion ERC-721 with on-chain traits
DreamNFT.sol            - Dream ERC-721 with IPFS metadata
DreamEngine.sol         - Sleep cycles, dream minting, quality calculation
EvolutionEngine.sol     - Evolution triggers, path resolution
BreedingEngine.sol      - Breeding logic, trait inheritance
Marketplace.sol         - Dream NFT trading
Staking.sol             - $DREAM staking for bonuses
```

### Backend Services
- **Dream Generator:** AI service for procedural content (images, text, audio)
- **Companion State:** Off-chain state management (hunger decay, happiness, etc.)
- **Sleep Scheduler:** Manages sleep cycles and dream generation timing
- **IPFS Pinner:** Pins dream content to IPFS, stores CID on-chain

### Frontend
- **Companion Dashboard:** View stats, feed, play, sleep controls
- **Dream Journal:** Browse companion's dream history
- **Mint Interface:** Preview and mint dreams as NFTs
- **Gallery:** Browse and trade dreams
- **Evolution Lab:** Track evolution progress, perform rituals
- **Breeding Center:** Match companions, breed offspring

## Token Utility

| Action | $DREAM Cost |
|--------|-------------|
| Mint companion (Gen-0) | 10,000 |
| Feed companion | 50-200 |
| Premium sleep environment | 500 |
| Mint dream NFT | 1,000 |
| Evolution ritual | 5,000-50,000 |
| Breeding | 10,000 |
| Rename companion | 500 |
| Premium traits unlock | 2,000 |

## Gamification

### Tiers
| Tier | Requirement | Perks |
|------|-------------|-------|
| Dreamer | 1 companion | Basic features |
| Keeper | 10 dreams minted | 5% mint discount |
| Shepherd | 5 companions | Breeding unlocked |
| Oracle | 100 dreams, 1 Legendary+ dream | Dream prediction game |
| Dreamweaver | Transcendent companion | Create custom dream themes |

### Achievements
- First Dream: Mint your first dream
- Lucid: Mint a Legendary dream
- Inception: Collaborative dream with another user
- Morpheus: Own 50+ dreams
- Architect: Complete 5 dream collections

## PoC Scope (MVP)
1. Basic companion minting with random traits
2. Simplified sleep/dream cycle (fixed 8h)
3. AI-generated dream images (DALL-E/Midjourney API)
4. Dream NFT minting with basic metadata
5. Simple marketplace for dream trading
6. Bond level that affects dream quality
7. One evolution path per companion type

## Future Expansions
- VR dream exploration
- Dream worlds (shared dream spaces)
- Companion mini-games
- Cross-chain companion bridging
- Physical merchandise tied to dream NFTs
- Dream soundtracks as music NFTs

## Revenue Model
- 2.5% marketplace fee on dream NFT trades
- Premium companion sales (limited editions)
- Evolution ritual fees
- Premium environments and customization
- Partnership dream collections (branded dreams)

---

*Spec Version: 2.0 | Author: Claw | Created: 2026-02-04*
