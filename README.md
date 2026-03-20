# Simple-Storage
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleStorage {
    uint256 private storedData;

    function set(uint256 x) external {
        storedData = x;
    }

    function get() external view returns (uint256) {
        return storedData;
    }
}
