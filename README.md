# SafePal test: S1 review, security findings, real costs and who should buy it

If you want the short answer: **the SafePal S1 is a good $49.99 buy for someone who wants QR-code signing, broad coin support and a screen on the device.** It is not the best choice if your main requirement is fully inspectable, reproducibly buildable firmware.

SafePal’s case rests on some strong fundamentals: private keys stay on the hardware wallet, transactions are confirmed on its own screen, and the S1 communicates by QR code rather than Bluetooth, Wi-Fi or NFC. Against that, only part of the firmware is public, outside researchers cannot rebuild the device firmware from it, and the most detailed independent hardware examination is still Kraken Security Labs’ 2021 report. SafePal has not had a reported theft traced to a flaw in its devices, but that is reassuring rather than conclusive proof.

I earn a commission if you buy through my links. That does not add to your price. I would rather you buy the right model once than click, return the wallet and leave both of us worse off.

**Want the lowest-priced SafePal with genuinely air-gapped QR signing?**
[👉 Buy the SafePal S1 from SafePal’s official store](https://www.safepal.com/store/s1?ref=mjg0mjj)

## SafePal models and prices at a glance

These are one-time hardware purchases, not subscriptions. Prices below exclude VAT, import duty and shipping where applicable.

| Model | Price | Connection to your phone | Main differences | Where to buy |
| --- | ---: | --- | --- | --- |
| **SafePal S1** | **$49.99** | QR codes via its camera and your phone | Cheapest model; air-gapped signing; no Bluetooth, Wi-Fi or NFC; 400 mAh battery | [ Get the S1 at $49.99](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal S1 Pro** | **$89.99** | QR codes | Same general air-gapped approach, with an aluminum-and-glass body and a larger battery | [ Open SafePal’s official store to compare](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal X1** | **$69.99** | Bluetooth, plus USB-C for charging and updates | Has a keypad and battery, but transactions travel over Bluetooth; it is not air-gapped | [ Open SafePal’s official store to compare](https://www.safepal.com/store/s1?ref=mjg0mjj) |

The links in that table use my S1 affiliate link; if you are comparing S1 Pro or X1, you can move to the other models from SafePal’s store.

For most budget buyers, the important distinction is simple. **S1 and S1 Pro are air-gapped. X1 is not.** SafePal’s X1 product page carried a “100% air-gapped signing” badge during late-2026 testing, and SafePal told a German reviewer it would remove that wording. Its own help material describes a Bluetooth connection. SafePal says pairing uses ECDH key agreement and subsequent traffic uses AES encryption, but it did not cite an independent assessment of that claim.

If you specifically want no radio connection, ignore that badge and buy the S1 or S1 Pro.

## What you get with the S1, and what its security model actually does

The S1 combines a color screen, buttons, a camera and a 400 mAh battery in a small hardware wallet. SafePal specifies up to 20 days of battery life based on ten minutes of use per day. That is a manufacturer estimate, not an independently reproduced runtime, and your mileage will depend on screen time and how often you use it.

Its basic security workflow is sound on paper:

1. Your phone or computer prepares a transaction.
2. Information passes to the S1 as a QR code.
3. You inspect the transaction details on the S1’s screen and approve them there.
4. The S1 signs with a key that remains on the device.
5. The signature returns to your phone by QR code for broadcasting.

SafePal lists an **EAL6+ secure element**, a true random number generator, security sensors and an anti-tamper mechanism. EAL6+ is a significant certification level, but there are two caveats worth knowing. SafePal does not clearly identify the chip manufacturer, and reviewers have not been able to tie the claim to a public certificate they can independently check. Treat “EAL6+” as SafePal’s specification, not as the end of the security inquiry.

The screen matters just as much as the secure chip. When you verify an address or amount on the wallet itself, you reduce your dependence on what a compromised phone displays. That does not protect you if you sign a malicious contract or approve a transaction whose real effect you do not understand.

SafePal supports Bitcoin, Ethereum and EVM networks, Solana and a wide range of other assets, with swaps, staking, NFTs and app connections available through its broader software ecosystem. All SafePal models pair with the SafePal app on iOS and Android, and there is also a browser extension. **There is no Bitcoin-only S1 edition.**

## The Kraken Security Labs report: serious findings, but not a seed-stealing hack

A fair SafePal review cannot reduce Kraken’s work to either “the S1 was hacked” or “the findings were fixed, so they never mattered.” Both statements are misleading.

Kraken Security Labs disclosed its findings to SafePal on **November 18, 2020**, and published them on **February 16, 2021**. It tested hardware revision **S1P_Ver03** and devices received with firmware **v1.0.17**. Its researchers did not extract the recovery seed or steal cryptocurrency. They did find weaknesses that deserved fixing.

### Tamper detection was easier to defeat than the marketing suggested

SafePal’s documentation described sensors and a self-destruction mechanism that would erase private keys and wallet data when an attack was detected.

Kraken found that opening the case did not trigger a tamper event. It also found that after disassembly stopped the device booting, reconnecting a particular pin could restore operation without erasing its contents. Further testing and discussion with SafePal indicated that data erasure required two conditions: the device had to be powered on, and that pin had to remain disconnected for more than ten seconds.

That is a much narrower protection than a buyer might imagine from general language about self-destruction. Someone stealing an unattended wallet could potentially study its behavior before applying power. The finding concerned physical tamper resistance, not remote extraction of keys over the internet.

### An older firmware version could be installed without detection

Kraken upgraded a wallet to **v1.0.18**, then used a flash programmer to write **v1.0.17** back onto it. The downgrade went undetected and the wallet continued working. That created a downgrade-attack concern, particularly if an older version contained a known weakness.

SafePal released **firmware V1.0.24** to address the findings, and later accounts specifically identify it as fixing the downgrade issue.

### SafePal also had a GPL-source-code problem

The S1 contained GPLv2-licensed U-Boot and Linux components. Kraken said SafePal was required to provide corresponding source code and reported that its requests were refused. SafePal subsequently promised that S1 firmware would be open-sourced in 2021. That did not, by itself, result in the complete, buildable repository a reviewer can use to verify a shipped device.

Kraken’s hardware work also helps explain why the S1 behaves differently from a typical microcontroller-based wallet. It identified an Allwinner-family processor, external flash, embedded Linux and an Android boot image. Linux-based designs can offer flexibility, but securing boot, updates and external storage takes care; the operating system label alone says nothing about whether that work was done well.

**The practical takeaway:** Kraken’s report is evidence against trusting marketing language uncritically. It is not evidence that S1 owners’ seed phrases were extracted, and it should not automatically disqualify a wallet whose downgrade issue was patched. It should, however, make you cautious about treating SafePal’s security claims as independently verified.

## Is the SafePal S1 open source?

Only partly. This is SafePal’s biggest transparency problem, and much of the confusion comes from companies and reviewers using “open source” to mean different things.

SafePal publishes S1 firmware material on GitHub under **GPL-3.0**. The code is not a fake interface mock-up. Analysis by WalletScrutiny described onboarding logic, QR handling, device metadata and interaction with the secure element. But the published tree is an **application-layer snapshot**, primarily covering screens and wallet workflows.

What is missing matters:

- code that creates keys and signs transactions;
- the secure-chip implementation or SDK;
- hardware-abstraction components and other libraries;
- the bootloader;
- headers and configuration files required by the repository;
- a complete build system and instructions for reproducing the released firmware.

WalletScrutiny’s own S1 page therefore says public code exists on GitHub while also assigning the status **“No source code available”** and “Passed 8 of 10 tests.” That is not a contradiction once you understand its method. It stopped at the test for code that is current, complete and sufficient to verify the product. Its strict standard treats a device whose current firmware cannot be matched to current public source as closed for verification purposes.

Published code was also reported as lagging behind shipped firmware, with no S1 Pro repository and no way for an ordinary buyer to compile the published material and compare it with the binary SafePal distributes. SafePal said in August 2025 that its devices refuse unofficial firmware and that it was evaluating verifiable builds.

SafePal’s own S1 page uses a more limited formulation, saying that “essential aspects” of private-key-generation and other code are open source. That is closer to the evidence than calling the whole wallet fully open source, but it still does not give an outside researcher enough to reproduce and verify the shipped firmware.

**My interpretation:** partial source publication is better than no source at all. It can help researchers spot mistakes in interface logic or understand QR protocols. It does **not** let you prove that the secure element and closed signing code handle keys as promised.

WalletScrutiny’s distinction is especially useful because open-source branding often sounds binary. Either all the relevant code can be built and checked, or there is a portion you simply have to trust SafePal about. On the S1, that trusted portion includes some of the most sensitive parts.

## Independent audits and research: what is missing

I found no published independent security audit of the S1 that a buyer can inspect today. SafetyScorer likewise reported finding no published audit and no public bug bounty. Nor did late-2026 reviewers identify another deep hardware examination comparable to Kraken’s 2021 work.

That does not mean the S1 is insecure. It means its present security is harder to establish from public evidence than the specification sheet suggests.

Firmware maintenance is a better sign. SafePal’s official S1 history includes **V1.0.78 on January 26, 2026**, adding WLD and HBAR support and EIP-7702 approval revocation. A May 2026 review citing SafePal’s official upgrade page also reported **V1.0.79**, released **April 22, 2026**. A wallet from 2019 still receiving releases in 2026 is actively maintained, which matters far more than whether it is merely cheap.

Before using any wallet, install firmware only through SafePal’s official channel. Be wary of unexpected emails, letters or QR codes claiming your device urgently needs an update. That warning is especially relevant to SafePal buyers because phishing after its 2026 customer-data leak included fake firmware-update scares.

[👉 Check the official S1 product and upgrade information before ordering](https://www.safepal.com/store/s1?ref=mjg0mjj)

## SafePal’s 2026 data breach: what leaked, and whether it affects your coins

SafePal disclosed on **August 16, 2026** that an authorization flaw in a store plug-in used for order tracking allowed people to view other customers’ order information.

The first disclosed group covered approximately **39,798 customers** whose orders were placed between **March 2, 2025 and April 11, 2026**. Exposed fields included:

- names;
- email addresses;
- shipping addresses;
- phone numbers;
- order and purchase details.

On **November 28, 2026**, SafePal added **37,542 order-related records** from orders placed between **September 6, 2022 and March 1, 2025**. That second set included names, email addresses, countries, order IDs, products and payment IDs. Those figures describe two disclosed record groups, not necessarily 77,340 different people.

SafePal said recovery phrases, private keys and payment data were not exposed, and that it had found no evidence the incident itself compromised wallets or funds. That matches the technical distinction here: **this was an order-system breach, not a compromise of the hardware wallet’s key storage.**

It was still serious. Home addresses, phone numbers and knowledge of someone’s crypto purchase make convincing phishing and physical-mail fraud easier. Data was reportedly offered on a cybercrime forum, and affected customers subsequently received scam emails, calls and printed letters containing QR codes. Later phishing used fake websites rather than an attack on SafePal’s genuine wallet channels.

The response timeline also deserves scrutiny. Reporting by BleepingComputer said SafePal received an initial report in early May 2026 and treated it as isolated, finding the flaw after a fuller review began in July. SafePal later said it had removed more than 30 phishing sites, reduced data retention to 90 days and hired an external security firm. It also stated that help offered to people reporting losses was not a guarantee of compensation.

**Do you need to replace an S1 because of the breach?** No, not merely because your order information leaked. You do need to become more suspicious of messages about your order, warranty, shipping or firmware.

If you buy now, protect the delivery information you give out. Use only SafePal’s official store or its official Amazon storefront, avoid resellers with unclear sourcing, and run SafePal’s device-authenticity check during initial setup.

## Everyday costs beyond $49.99

The hardware price is straightforward. Using every feature in the SafePal app is not always free.

SafePal’s published fee information includes:

- **0.2%** on swap and bridge orders in its app, in addition to network and provider fees;
- trading Hyperliquid perpetuals through SafePal adds **0.05%** on top of Hyperliquid’s own fees;
- fiat buying and selling go through providers such as MoonPay, at those providers’ rates, and SafePal’s terms say providers may pay it a commission.

You do not have to use those services to keep and transfer crypto with an S1. Receiving and sending assets normally still involves blockchain network fees. If you mainly want cold storage, compare the total cost of buying assets and moving them on-chain rather than assuming the $49.99 device price is your entire cost.

There is no recurring S1 fee merely to hold the device. SafePal also includes a **one-year warranty for hardware wallets from the activation date**, according to its product information. Check the current return terms at checkout before paying if returns matter to you; a warranty and a no-questions-asked return policy are not the same thing.

## Backup and recovery are standard enough to be a real strength

The S1 uses a recovery phrase, with an optional passphrase. SafePal describes a PIN protecting someone from simply picking up your device, and says the key is deleted after multiple incorrect attempts.

Losing or breaking the S1 does not inherently destroy your coins. They are controlled by the recovery phrase on the blockchain, not physically stored inside the hardware. Recovery generally involves:

1. Obtaining a new wallet.
2. Choosing its restore-wallet option rather than creating a new wallet.
3. Setting a new PIN.
4. Entering your recovery words, plus your passphrase if you used one.
5. Checking that a receive address matches your existing wallet before moving funds.

Because SafePal uses standard BIP39 recovery phrases, a phrase can also be restored in other compatible wallets. Compatibility with a phrase does not guarantee identical address discovery for every asset and address type, so verify the specific coin and derivation path before concluding that funds are missing.

Three habits matter more than the brand printed on the device:

- Keep the recovery phrase offline, never in a phone note, cloud document or photo.
- Do not type it into a website, even one claiming to validate your wallet.
- Test recovery before moving a large balance. If you use a passphrase, back that up separately and understand that losing it can make an otherwise correct recovery phrase insufficient.

A metal backup is inexpensive compared with the cost of a single careless recovery-phrase storage mistake.

## S1 versus S1 Pro, X1 and rival wallets

### S1 or S1 Pro?

Buy the **S1** if your priorities are QR signing and minimum cost. It already provides the feature that distinguishes SafePal’s cheapest model from a Bluetooth device.

Spend **$40 more** on the S1 Pro if you specifically value its aluminum-and-glass construction and larger battery. Do not assume the extra money buys a fundamentally different signing architecture; both are presented as QR-signing devices. The published transparency concerns discussed above should also be part of your comparison rather than treating the more expensive model as automatically more verifiable.

### S1 or X1?

Choose the **S1** if air-gap is the point. It needs your phone’s camera but no wireless radio connection to the wallet.

Choose the **X1** only if Bluetooth convenience and its physical keypad are worth more to you than that architecture. SafePal’s encryption argument may be reasonable, but encrypted Bluetooth is still a different trust and attack model from QR-only communication. The X1’s update process was also awkward in a December 2026 hands-on test: downloading `upgrade.bin` by serial number on a computer, connecting by USB-C, entering upgrade mode and dragging the file onto a drive called `WALLET`. SafePal recommends manually checking SHA-256, which the reviewer could not do within the app. The same reviewer spent about 15 minutes on the update.

### S1 versus Trezor, Ledger and Bitcoin-focused alternatives

For a buyer deciding between the S1 and a Trezor Safe 3, the question is not whether $49.99 is low. It is whether saving roughly ten dollars against a roughly **€59** Trezor price is worth accepting SafePal’s partial-source and partial-verification trade-offs. One late-2026 German comparison listed the Trezor Safe 3 at €59 and characterized its software design as open source. It also supports both BIP39 and SLIP39 recovery approaches. If transparency and flexible recovery outrank QR-only signing, Trezor is the stronger fit.

A Ledger device makes more sense if your priority is broad third-party wallet integration and an established app ecosystem. Ledger’s firmware is not fully open source either, so do not buy it as a simple “open versus closed” choice; compare its specific model’s architecture, update workflow and integrations.

Blockstream Jade is better suited to someone focused on Bitcoin who wants a Bitcoin-oriented design. It costs more—Coin Bureau listed Jade Core at **$99**—and its connectivity and backup model differ, so it is not a direct like-for-like S1 replacement.

The S1’s strongest position is narrow and real: **among low-cost wallets, it offers screen-verified, QR-based signing at $49.99.** If you do not specifically want QR signing, you have less reason to overlook its verification and transparency shortcomings.

## Who should buy the S1, and who should skip it

**Buy it if:**

- your budget is around $50;
- you want to approve transactions on a device screen;
- you prefer QR codes over Bluetooth;
- you hold multiple coins and value broad network support;
- you are comfortable keeping some closed components and relying on SafePal’s security implementation.

**Skip it if:**

- you want to compile the firmware yourself and verify that it matches the device;
- you need a named, publicly documented secure-element certificate chain;
- a recent independent hardware audit is a purchasing requirement;
- you want a Bitcoin-only wallet;
- you want firmware updates entirely inside a polished desktop or mobile app without manual file handling;
- you consider the 2026 handling of customer order data disqualifying.

For those last two groups, the S1 can be cheap and still be the wrong purchase.

[👉 Order the SafePal S1 for $49.99 from the official store](https://www.safepal.com/store/s1?ref=mjg0mjj)

## How to set up a new S1 without creating avoidable risk

When your device arrives:

1. **Check the packaging and source.** If it did not come from SafePal directly or its official Amazon store, pause before entering a recovery phrase. Never use a phrase printed inside packaging by somebody else.
2. **Run SafePal’s authenticity check.** A reviewer testing the X1 saw the app confirm authentication with a timestamp and serial number; SafePal describes this as its device verification process.
3. **Update only from SafePal’s official site.** Verify downloads and hashes where SafePal provides them. Do not follow update links in unsolicited emails or QR-code letters.
4. **Generate a new wallet on the device.** Write the recovery phrase down offline and check every word. Do not use a recovery phrase supplied by a seller or shown in a setup tutorial.
5. **Decide on a passphrase deliberately.** It adds protection if the phrase is found, but also adds another secret whose loss can cost you access. Do not enable it casually and then forget what you used.
6. **Initialize with a small amount first.** Send a small test transaction, confirm the receiving address on the S1’s screen and practice receiving again.
7. **Verify backup and recovery before funding heavily.** Use SafePal’s seed-verification feature where available. The S1 firmware history added seed verification in **V1.0.30**, allowing users to check recorded seed phrases and an optional passphrase against those stored on the device without resetting it.
8. **Avoid signing what you have not understood.** Air-gap protects communication links. It cannot make a malicious token approval, phishing contract or wrong address safe merely because you signed it on hardware.

## Verdict: a strong budget product with a trust boundary you must accept

The S1 earns its place on price, useful hardware verification and genuinely air-gapped QR communication. Its firmware remains actively maintained, and there is no reported incident in which a flaw in a SafePal device or its firmware caused customer funds to be stolen.

The reasons to hesitate are equally concrete. The published repository is not a complete firmware source tree, the build cannot be reproduced to verify shipped binaries, the secure-element claim is not backed by the public chip and certificate detail some buyers will want, and there is no recent comparable public hardware examination. SafePal’s 2026 breach did not expose recovery phrases or private keys, but it exposed highly useful information for targeted scams and weakened confidence in its customer-data practices.

That makes the S1 a sensible purchase for a cost-conscious, multichain user who understands that trade-off. It is a poor fit for a buyer whose definition of security requires independent verifiability at every layer.

If that trade-off works for you, the price is difficult to argue with: **$49.99 once, no subscription and no radio-based signing connection.**

[👉 Buy the SafePal S1 through my affiliate link at SafePal](https://www.safepal.com/store/s1?ref=mjg0mjj)
