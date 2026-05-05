// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract SimpleDex {
    IERC20 public token; // The token being traded against USDC
    IERC20 public usdc;  // Native gas/reserve token on Arc

    uint200 public tokenReserve;
    uint200 public usdcReserve;

    constructor(address _token, address _usdc) {
        token = IERC20(_token);
        usdc = IERC20(_usdc);
    }

    // Returns the amount of tokens to receive for a given input
    function getAmountOut(uint256 inputAmount, uint256 inputReserve, uint256 outputReserve) public pure returns (uint256) {
        require(inputReserve > 0 && outputReserve > 0, "Invalid reserves");
        uint256 inputAmountWithFee = inputAmount * 997; // 0.3% fee
        uint256 numerator = inputAmountWithFee * outputReserve;
        uint256 denominator = (inputReserve * 1000) + inputAmountWithFee;
        return numerator / denominator;
    }

    // Swap USDC for Tokens
    function swapUSDCForToken(uint256 _usdcAmount) public {
        uint256 tokenOut = getAmountOut(_usdcAmount, usdcReserve, tokenReserve);
        usdc.transferFrom(msg.sender, address(this), _usdcAmount);
        token.transfer(msg.sender, tokenOut);
        
        // Update reserves (simplified)
        usdcReserve += uint200(_usdcAmount);
        tokenReserve -= uint200(tokenOut);
    }

    // Add Liquidity (Initial)
    function addLiquidity(uint256 _tokenAmount, uint256 _usdcAmount) public {
        token.transferFrom(msg.sender, address(this), _tokenAmount);
        usdc.transferFrom(msg.sender, address(this), _usdcAmount);
        tokenReserve += uint200(_tokenAmount);
        usdcReserve += uint200(_usdcAmount);
    }
}# arctest
