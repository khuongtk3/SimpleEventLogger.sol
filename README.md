# SimpleEventLogger.sol
Contract deployed via Web3 SimpleEventLogger.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleEventLogger {
    event Logged(address sender, string message);

    function log(string memory _msg) public {
        emit Logged(msg.sender, _msg);
    }
}
