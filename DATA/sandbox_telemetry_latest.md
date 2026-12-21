# sandbox_telemetry_parse — 2026-12-21 16:21:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6706769 lines=14549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6543 |
| `process_role_sample` | 6543 |
| `store_fuse_start` | 1451 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 6543} |
| `chromeGpuPssKb` | {'int': 6543} |
| `chromeOtherPssKb` | {'int': 6543} |
| `chromeProcesses` | {'int': 6543} |
| `chromeProfiles` | {'int': 6543} |
| `chromeRendererMaxPssKb` | {'int': 6543} |
| `chromeRendererPssKb` | {'int': 6543} |
| `chromeRenderers` | {'int': 6543} |
| `chromeTabs` | {'int': 6543} |
| `chromeTabsProbedProfiles` | {'int': 6543} |
| `chromeUtilityPssKb` | {'int': 6543} |
| `desktopPssKb` | {'int': 6543} |
| `hostPssKb` | {'int': 6543} |
| `kind` | {'str': 6543} |
| `memAvailableKb` | {'int': 6543} |
| `memTotalKb` | {'int': 6543} |
| `otherPssKb` | {'int': 6543} |
| `processes` | {'int': 6543} |
| `pssFallbackProcesses` | {'int': 6543} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6543} |
| `boundedLogPssKb` | {'int': 6543} |
| `boxNodeOtherPssKb` | {'int': 6543} |
| `cookiePersistPssKb` | {'int': 6543} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6543} |
| `execDaemonWindowProcesses` | {'int': 6543} |
| `execDaemonWindowPssKb` | {'int': 6543} |
| `kind` | {'str': 6543} |
| `playwrightServerPssKb` | {'int': 6543} |
| `playwrightWorkerPssKb` | {'int': 6543} |
| `sandHostPssKb` | {'int': 6543} |
| `sessionSyncPssKb` | {'int': 6543} |
| `supervisorPssKb` | {'int': 6543} |
| `uaGovernorPssKb` | {'int': 6543} |
| `unrecognizedNodeProcesses` | {'int': 6543} |
| `unrecognizedNodePssKb` | {'int': 6543} |
| `webBotAuthPssKb` | {'int': 6543} |
| `windowRouterPssKb` | {'int': 6543} |
| `xfcePanelPssKb` | {'int': 6543} |
| `xvfbPssKb` | {'int': 6543} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1451} |
| `kind` | {'str': 1451} |
| `source` | {'str': 1451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6543 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
