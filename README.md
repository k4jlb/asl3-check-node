# ASL3 Check Node

**Is my AllStarLink node healthy?** One line, pasted on your node, checks it and tells you in
plain words. It **only looks and changes nothing.**
Works on any AllStarLink 3 (ASL3) node, with or without 44Net or Tailscale. Built by K4JLB.

<a name="run"></a>

> [!TIP]
> ## ✅ Test your node: copy this one line
>
> Log in to your node with SSH, paste it, and press Enter. It only looks and **changes nothing.**
>
> ```
> cd ~ && curl -fLO https://raw.githubusercontent.com/k4jlb/asl3-check-node/main/check-node.sh && sha256sum check-node.sh && sudo bash check-node.sh
> ```

It first prints a fingerprint (a long line of letters and numbers). It should be exactly:
`fed0adba5d8605b409afb9996e126bec411ae718519a866ff24790bbb301ef94`

> [!WARNING]
> **⏳ Wait 3 minutes after a reboot or power-up before you run it.**
> Too soon, and you may see problems that go away on their own.

## Reading the result

It shows in color on your screen:

- 🟢 **OK**: good.
- 🟡 **NOTE**: information only. Nothing to fix.
- 🔴 **PROBLEM**: something to look at. The **FIX** line right under it says what to do.

When everything is fine, the last line is green, for example:
**AllStar, 44Net and Tailscale check out: 44Net and Tailscale are working together with no problems.**
(On a node without 44Net or Tailscale it names only what you have.)
If anything is wrong, the last line is red and says how many problems it found.

A red **NEWER VERSION** line at the top only means GitHub has a newer script. It is not a
problem with your node. If the line is about **Check Node**, paste the [one line at the top](#run)
again. If it is about the **44Net + Tailscale setup script**, use the line it shows right under it.

## What it checks

1. **AllStar** is running and your node is registered.
2. **44Net** tunnel is up and talking to the 44Net server (if you have 44Net).
3. **Tailscale** is up and logged in (if you have Tailscale).
4. **44Net and Tailscale together** keep out of each other's way (only on nodes with both).
5. **Firewall:** your public 44Net address only lets in AllStar (and EchoLink or VOTER).
   Anything else open there shows in **red**.
6. **IPv6** is off (only matters with 44Net).
7. **Name lookups (DNS)** work.
8. **Clock** is set from the internet.

Things you do not use are skipped, not counted as problems.

It never fixes anything by itself. For a few simple things (AllStar, the 44Net tunnel or
Tailscale stopped, Tailscale logged out, or the clock not set) it shows one command to cut and
paste that starts or restarts that part, logs in, or restarts the node. Firewall and setup problems are only reported, with the step on the
[44Net + Tailscale page](https://github.com/k4jlb/asl3-44net-tailscale) that fixes them.

The NEWER VERSION line reads two small version numbers from GitHub, sends nothing about your
node, and says nothing if GitHub cannot be reached. On a node with 44Net, it also asks the website
ifconfig.me which internet address it sees, to tell you if you go out through 44Net.

## See the version

```
bash check-node.sh --version
```

## Remove it

The check changes nothing, so there is nothing to undo.

> [!CAUTION]
> **🛑 DO NOT RUN NOW. Only if you want to delete the downloaded check file:**
>
> ```
> rm ~/check-node.sh
> ```

## For the curious

- Version history: [CHANGELOG.md](CHANGELOG.md).
- Tests (run on any Linux computer, not needed on a node): [tests/test-check-node.sh](tests/test-check-node.sh).
- Check Node used to live on the 44Net + Tailscale page. That copy still works, but new
  versions come out here.

## License

GPL v3. See [LICENSE](LICENSE).

## Contact

K4JLB: [k4jlb@outlook.com](mailto:k4jlb@outlook.com)

## More ham radio tools by K4JLB

- [ASL3 44Net + Tailscale](https://github.com/k4jlb/asl3-44net-tailscale): makes 44Net Connect (WireGuard) and Tailscale work together on an ASL3 node. Script by BUBBA KD4HZN.
- [StumpyWare (Connect Lookup)](https://github.com/k4jlb/stumpyware): a live web page that shows who is connected to your AllStarLink node, now and in the last 24 hours.
- [ASL3 Net Logger](https://github.com/k4jlb/asl3-net-logger): a net check-in log and printable roster for your ASL3 node.
- [ASL3 Favorites Sync](https://github.com/k4jlb/asl3-favorites-sync): keeps the favorites list the same on all your ASL3 nodes.
