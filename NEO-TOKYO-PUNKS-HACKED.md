 * https://discord.com/channels/896840610269495306/896840610269495311/1412487048560115732 
 * https://soneium.blockscout.com/address/0x7ACE0885fE2c9Eba71175bc33FebeB702723C774?tab=contract
 * https://discord.com/channels/896840610269495306/896840610269495311/1412987479941709865

```
・コントラクトのバグは発生していない。
・1ウォレットあたり1枚ミントの制限は正常に動いている。
・攻撃者は複数のウォレットを作成し、直コンでミントを行った。
・原因はSonova側がフリーミント期間が終了したらミントを止める機能をコントラクトに書いていなかった事。
```



```
// SPDX-License-Identifier: MIT
// Compatible with OpenZeppelin Contracts ^5.0.0
pragma solidity ^0.8.22;
import {ERC721} from "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import {ERC721Pausable} from "@openzeppelin/contracts/token/ERC721/extensions/ERC721Pausable.sol";
import {Ownable} from "@openzeppelin/contracts/access/Ownable.sol";
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";  


contract BasicERC721 is ERC721, ERC721Pausable, Ownable, ReentrancyGuard {
    error ExceedsMaxPerWallet();
    error ExceedsMaxSupply();
    error InsufficientPayment();

    event Minted(address indexed to, uint256 quantity);
    event Withdrawn(address indexed owner, uint256 amount);

    uint256 public immutable maxSupply;
    uint256 public immutable price;
    uint256 public immutable maxPerWallet;
    address public immutable paymentRecipient;

    string private _tokenBaseURI;
    uint256 private _nextTokenId;

    mapping(address => uint256) private mintedPerWallet;

    constructor(
        string memory name,
        string memory symbol,
        string memory tokenBaseURI,
        address initialOwner,
        uint256 _maxSupply,
        uint256 _price,
        uint256 _maxPerWallet,
        address _paymentRecipient  
    ) ERC721(name, symbol) Ownable(initialOwner) {
        _tokenBaseURI = tokenBaseURI;
        maxSupply = _maxSupply;
        price = _price;
        maxPerWallet = _maxPerWallet;
        paymentRecipient = _paymentRecipient;
    }

    function mint(uint256 quantity) public payable {
        if(price!=0){
            if(msg.value < price * quantity) revert InsufficientPayment();
        }
        
        if(_nextTokenId + quantity > maxSupply) revert ExceedsMaxSupply();

        if(maxPerWallet !=0){
            if(mintedPerWallet[msg.sender] + quantity > maxPerWallet) revert ExceedsMaxPerWallet();
        }

        for (uint256 i = 0; i < quantity; i++) {
            uint256 tokenId = _nextTokenId++;
            _safeMint(msg.sender, tokenId);
        }

        mintedPerWallet[msg.sender] += quantity;
        emit Minted(msg.sender, quantity);
    }

   function tokenURI(
        uint256 tokenId
    ) public view override returns (string memory) {
        _requireOwned(tokenId);
        return _tokenBaseURI;
    }

    function totalMinted() public view returns (uint256) {
        return _nextTokenId;
    }

    function mintedByWallet(address wallet) public view returns (uint256) {
        return mintedPerWallet[wallet];
    }

    // ----- only owner
    function withdraw() public onlyOwner nonReentrant {
        uint256 balance = address(this).balance;
        (bool success, ) = paymentRecipient.call{value: balance}("");
        require(success, "Transfer failed");
        emit Withdrawn(paymentRecipient, balance);
    }

    function setBaseURI(string memory _newBaseURI) public onlyOwner {
        _tokenBaseURI = _newBaseURI;
    }

    function pause() public onlyOwner {
        _pause();
    }

    // The following functions are overrides required by Solidity.
    function unpause() public onlyOwner {
        _unpause();
    }

    function _update(address to, uint256 tokenId, address auth)
        internal
        override(ERC721, ERC721Pausable)
        returns (address)
    {
        return super._update(to, tokenId, auth);
    }
}

```

<img width="623" height="708" alt="image" src="https://github.com/user-attachments/assets/7066824c-1655-4023-bad3-efd5fba1670b" />


<img width="880" height="708" alt="image" src="https://github.com/user-attachments/assets/5385a31b-6b0f-46fa-816b-0c3f82c461d1" />
