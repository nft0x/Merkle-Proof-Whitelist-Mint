# Merkle-Proof-Whitelist-Mint
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/utils/cryptography/MerkleProof.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/token/ERC721/ERC721.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/access/Ownable.sol";

contract MerkleWhitelistNFT is ERC721, Ownable {
    bytes32 public merkleRoot;
    uint256 public maxSupply = 5000;
    uint256 private _nextTokenId;
    mapping(address => bool) public hasMinted;

    constructor() ERC721("MerkleNFT", "MWL") Ownable(msg.sender) {}

    function setMerkleRoot(bytes32 _merkleRoot) public onlyOwner {
        merkleRoot = _merkleRoot;
    }

    function whitelistMint(bytes32[] calldata proof) public {
        require(!hasMinted[msg.sender], "Already minted");
        require(_nextTokenId < maxSupply, "Sold out");
        bytes32 leaf = keccak256(abi.encodePacked(msg.sender));
        require(MerkleProof.verify(proof, merkleRoot, leaf), "Invalid proof");

        hasMinted[msg.sender] = true;
        _safeMint(msg.sender, _nextTokenId++);
    }
}
