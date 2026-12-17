Title

CTF 2 Fallout

CTF 2 Fallout

本篇是 Ethernaut 第 2 關 Fallout 的解題紀錄。這一關的重點是 Solidity 舊版建構子的寫法，以及函式名稱打錯一個字就可能讓任何人奪走合約控制權。

關卡連結：https://ethernaut.openzeppelin.com/level/2

題目說明

過關條件：取得合約的 owner 權限。

solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.6.0;

import "openzeppelin-contracts-06/math/SafeMath.sol";

contract Fallout {
    using SafeMath for uint256;

    mapping(address => uint256) allocations;
    address payable public owner;

    /* constructor */
    function Fal1out() public payable {
        owner = msg.sender;
        allocations[owner] = msg.value;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "caller is not the owner");
        _;
    }

    function allocate() public payable {
        allocations[msg.sender] = allocations[msg.sender].add(msg.value);
    }

    function sendAllocation(address payable allocator) public {
        require(allocations[allocator] > 0);
        allocator.transfer(allocations[allocator]);
    }

    function collectAllocations() public onlyOwner {
        msg.sender.transfer(address(this).balance);
    }

    function allocatorBalance(address allocator) public view returns (uint256) {
        return allocations[allocator];
    }
}
代碼解說
1. 狀態變數
allocations：記錄每個地址存進合約的金額（單位 wei）。
owner：合約擁有者，型別是 address payable，可以接收 ETH。
using SafeMath for uint256：讓 uint256 可以使用 .add() 等安全運算，避免溢位（0.8.0 以前的版本需要這個函式庫）。
2. 「建構子」 Fal1out()
註解寫著 /* constructor */，作者的本意是把它當成建構子，在部署時設定 owner。
但函式名稱是 Fal1out（數字 1），和合約名稱 Fallout（字母 l）不一樣。
因此它不是建構子，只是一個 public payable 的普通函式，任何人在任何時候都可以呼叫。
3. onlyOwner 修飾子
檢查 msg.sender == owner，不是 owner 就 revert。
只套用在 collectAllocations() 上。
4. 資金相關函式
allocate()：把傳入的 ETH 記到呼叫者的 allocations。
sendAllocation(allocator)：把某個地址的 allocation 轉回給該地址。
collectAllocations()：owner 專用，把合約內所有 ETH 轉給呼叫者。
allocatorBalance(allocator)：查詢某個地址的 allocation。
合約互動

在關卡頁面按 F12 開啟 Console，contract 是已連線的合約物件，player 是自己的錢包地址。

js
// 查詢目前 owner
await contract.owner()
// '0x0000000000000000000000000000000000000000'

// 查詢自己在合約裡的 allocation（單位 wei）
(await contract.allocatorBalance(player)).toString()
// '0'

// 查詢自己錢包的 ETH 餘額（單位 ether）
await getBalance(player)

// 查詢合約持有的 ETH
await getBalance(contract.address)
漏洞分析
在 Solidity 0.4.22 以前，建構子是寫成和合約同名的函式，只在部署時執行一次。
本關的函式名稱打錯一個字，編譯器不會報錯，只會把它當成一般的公開函式。
結果就是：任何人呼叫 Fal1out()，都能把 owner 改成自己，進而呼叫 collectAllocations() 領走合約裡所有 ETH。
真實案例：Rubixi 合約改名時，建構子的名稱沒有跟著改，導致任何人都能把自己設成 owner，取走合約資金。

修正方式：0.4.22 起可以使用 constructor 關鍵字，0.5.0 起則只能使用 constructor。

solidity
constructor() public payable {
    owner = msg.sender;
    allocations[owner] = msg.value;
}
## 解題思路

這關的目標是成為 owner，因此先找出合約中會修改 `owner` 的地方。整份合約只有 `Fal1out()` 有寫入 `owner = msg.sender`，`onlyOwner` 只是讀取 `owner` 進行比對，不會改變它的值。`Fal1out()` 上方的註解標示為 `/* constructor */`，但比對名稱後可以發現，合約名稱是 `Fallout`，函式名稱是 `Fal1out`，第四個字元是數字 `1` 而不是字母 `l`，因此這個函式不是建構子，而是一般函式；加上合約版本為 `^0.6.0`，這個版本的建構子必須使用 `constructor` 關鍵字宣告，也可以確認 `Fal1out()` 不會被當成建構子。接著檢查它的存取限制，`Fal1out()` 的可見性是 `public`，而且沒有套用 `onlyOwner` 等修飾子，代表任何地址都可以在部署後呼叫它。綜合以上，只要由自己的地址呼叫 `Fal1out()`，`msg.sender` 就會被寫入 `owner`，達成本關目標。

## 解題方法

1. 呼叫 `Fal1out()`，把自己設成 owner（不需要附 ETH）：

   ```js
   await contract.Fal1out()
   ```

2. 確認 owner 已經是自己：

   ```js
   (await contract.owner()) === player
   // true
   ```

3. （選擇性）把合約裡的 ETH 領走：

   ```js
   await contract.collectAllocations()
   ```

4. 回到關卡頁面按 **Submit instance**，完成本關。
