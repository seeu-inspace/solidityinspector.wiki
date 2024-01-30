## Index
- [Gas optimizations](#gas-optimizations)
- [Non-critical issues](#non-critical-issues)
- [Low issues](#low-issues)
- [Medium severity issues](#medium-severity-issues)
- [High severity issues](#high-severity-issues)

## Gas optimizations

### Using bools for storage incurs overhead

Use uint256 for true/false to avoid a Gwarmaccess (100 gas), and to avoid Gsset (20000 gas) when changing from ‘false’ to ‘true’, after having been ‘true’ in the past.

**References**
- [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/58f635312aa21f947cae5f8578638a85aa2519f5/contracts/security/ReentrancyGuard.sol#L23-L27)

## Non-critical issues

## Low issues

## Medium severity issues

## High severity issues