# TaskManager.sol
Base - Smart Contract Deployed by Remix TaskManager.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract TaskManager {
    struct Task {
        string name;
        bool done;
    }

    Task[] public tasks;

    function addTask(string memory _name) public {
        tasks.push(Task(_name, false));
    }

    function completeTask(uint _index) public {
        tasks[_index].done = true;
    }

    function getTaskCount() public view returns (uint) {
        return tasks.length;
    }
}
