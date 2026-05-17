# Basic Bank

Solana Anchor 程序 — 一个简单的银行系统，用户可以存入和提取 SOL。

## Instructions

| 指令 | 描述 |
|------|------|
| `initialize` | 初始化 Bank PDA，记录总存款 |
| `create_user_account` | 为用户创建 PDA（seeds: `["user-account", user.key]`），存储 owner 和 balance |
| `deposit` | 存入 SOL，更新用户余额和银行总存款 |
| `withdraw` | 提取 SOL，扣除用户余额和银行总存款 |
| `get_balance` | 查询用户存款余额 |

## 核心概念

### deposit — 用 CPI

用户钱包的 owner 是 **System Program**，basic_bank 无权直接修改其 lamports。
因此必须通过 CPI（跨程序调用）让 System Program 来执行转账：

```
system_instruction::transfer(user, bank, amount)
  → solana_program::program::invoke(ix, accounts)
```

### withdraw — 直接改 lamports

Bank PDA 的 owner 是 **basic_bank 程序自身**，所以可以直接操作其 lamports：

```rust
**bank_account_info.try_borrow_mut_lamports()? -= amount;
**user.try_borrow_mut_lamports()? += amount;
```

取款时会保留 Bank PDA 的 rent-exempt 最低余额，防止账户被回收。

## 账户结构

- **Bank**: `total_deposits: u64` — 跨所有用户的存款总额（实际 SOL 存储在 Bank PDA 的 lamports 中，非账户数据内）
- **UserAccount**: `{ owner: Pubkey, balance: u64 }` — 每个用户的 PDA，记录其在银行的存款

## 运行

```bash
anchor test
```

## Tests

| Test | 说明 |
|------|------|
| Initializes the bank account | 创建 Bank，验证 total_deposits = 0 |
| Creates a user account | 创建 User PDA，验证 owner 和 balance |
| Deposits funds into the bank | 存入 1 SOL，验证链上余额和程序内记录 |
| Retrieves user balance | 读取用户余额 (`.view()`) |
| Withdraws funds from the bank | 提取 0.5 SOL，验证余额更新 |
