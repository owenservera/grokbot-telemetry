# sandbox_telemetry_parse — 2026-12-15 04:57:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2267143 lines=4977
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2213 |
| `process_role_sample` | 2213 |
| `store_fuse_start` | 543 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2213} |
| `chromeGpuPssKb` | {'int': 2213} |
| `chromeOtherPssKb` | {'int': 2213} |
| `chromeProcesses` | {'int': 2213} |
| `chromeProfiles` | {'int': 2213} |
| `chromeRendererMaxPssKb` | {'int': 2213} |
| `chromeRendererPssKb` | {'int': 2213} |
| `chromeRenderers` | {'int': 2213} |
| `chromeTabs` | {'int': 2213} |
| `chromeTabsProbedProfiles` | {'int': 2213} |
| `chromeUtilityPssKb` | {'int': 2213} |
| `desktopPssKb` | {'int': 2213} |
| `hostPssKb` | {'int': 2213} |
| `kind` | {'str': 2213} |
| `memAvailableKb` | {'int': 2213} |
| `memTotalKb` | {'int': 2213} |
| `otherPssKb` | {'int': 2213} |
| `processes` | {'int': 2213} |
| `pssFallbackProcesses` | {'int': 2213} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2213} |
| `boundedLogPssKb` | {'int': 2213} |
| `boxNodeOtherPssKb` | {'int': 2213} |
| `cookiePersistPssKb` | {'int': 2213} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2213} |
| `execDaemonWindowProcesses` | {'int': 2213} |
| `execDaemonWindowPssKb` | {'int': 2213} |
| `kind` | {'str': 2213} |
| `playwrightServerPssKb` | {'int': 2213} |
| `playwrightWorkerPssKb` | {'int': 2213} |
| `sandHostPssKb` | {'int': 2213} |
| `sessionSyncPssKb` | {'int': 2213} |
| `supervisorPssKb` | {'int': 2213} |
| `uaGovernorPssKb` | {'int': 2213} |
| `unrecognizedNodeProcesses` | {'int': 2213} |
| `unrecognizedNodePssKb` | {'int': 2213} |
| `webBotAuthPssKb` | {'int': 2213} |
| `windowRouterPssKb` | {'int': 2213} |
| `xfcePanelPssKb` | {'int': 2213} |
| `xvfbPssKb` | {'int': 2213} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 543} |
| `kind` | {'str': 543} |
| `source` | {'str': 543} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2213 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
