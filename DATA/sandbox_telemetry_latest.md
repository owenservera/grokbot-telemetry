# sandbox_telemetry_parse — 2026-12-23 00:14:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8021085 lines=17407
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7824 |
| `process_role_sample` | 7824 |
| `store_fuse_start` | 1747 |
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
| `chromeBrowserPssKb` | {'int': 7824} |
| `chromeGpuPssKb` | {'int': 7824} |
| `chromeOtherPssKb` | {'int': 7824} |
| `chromeProcesses` | {'int': 7824} |
| `chromeProfiles` | {'int': 7824} |
| `chromeRendererMaxPssKb` | {'int': 7824} |
| `chromeRendererPssKb` | {'int': 7824} |
| `chromeRenderers` | {'int': 7824} |
| `chromeTabs` | {'int': 7824} |
| `chromeTabsProbedProfiles` | {'int': 7824} |
| `chromeUtilityPssKb` | {'int': 7824} |
| `desktopPssKb` | {'int': 7824} |
| `hostPssKb` | {'int': 7824} |
| `kind` | {'str': 7824} |
| `memAvailableKb` | {'int': 7824} |
| `memTotalKb` | {'int': 7824} |
| `otherPssKb` | {'int': 7824} |
| `processes` | {'int': 7824} |
| `pssFallbackProcesses` | {'int': 7824} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7824} |
| `boundedLogPssKb` | {'int': 7824} |
| `boxNodeOtherPssKb` | {'int': 7824} |
| `cookiePersistPssKb` | {'int': 7824} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7824} |
| `execDaemonWindowProcesses` | {'int': 7824} |
| `execDaemonWindowPssKb` | {'int': 7824} |
| `kind` | {'str': 7824} |
| `playwrightServerPssKb` | {'int': 7824} |
| `playwrightWorkerPssKb` | {'int': 7824} |
| `sandHostPssKb` | {'int': 7824} |
| `sessionSyncPssKb` | {'int': 7824} |
| `supervisorPssKb` | {'int': 7824} |
| `uaGovernorPssKb` | {'int': 7824} |
| `unrecognizedNodeProcesses` | {'int': 7824} |
| `unrecognizedNodePssKb` | {'int': 7824} |
| `webBotAuthPssKb` | {'int': 7824} |
| `windowRouterPssKb` | {'int': 7824} |
| `xfcePanelPssKb` | {'int': 7824} |
| `xvfbPssKb` | {'int': 7824} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1747} |
| `kind` | {'str': 1747} |
| `source` | {'str': 1747} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7824 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
