# sandbox_telemetry_parse — 2026-12-17 19:19:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5046448 lines=10956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4920 |
| `process_role_sample` | 4920 |
| `store_fuse_start` | 1106 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4920} |
| `chromeGpuPssKb` | {'int': 4920} |
| `chromeOtherPssKb` | {'int': 4920} |
| `chromeProcesses` | {'int': 4920} |
| `chromeProfiles` | {'int': 4920} |
| `chromeRendererMaxPssKb` | {'int': 4920} |
| `chromeRendererPssKb` | {'int': 4920} |
| `chromeRenderers` | {'int': 4920} |
| `chromeTabs` | {'int': 4920} |
| `chromeTabsProbedProfiles` | {'int': 4920} |
| `chromeUtilityPssKb` | {'int': 4920} |
| `desktopPssKb` | {'int': 4920} |
| `hostPssKb` | {'int': 4920} |
| `kind` | {'str': 4920} |
| `memAvailableKb` | {'int': 4920} |
| `memTotalKb` | {'int': 4920} |
| `otherPssKb` | {'int': 4920} |
| `processes` | {'int': 4920} |
| `pssFallbackProcesses` | {'int': 4920} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4920} |
| `boundedLogPssKb` | {'int': 4920} |
| `boxNodeOtherPssKb` | {'int': 4920} |
| `cookiePersistPssKb` | {'int': 4920} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4920} |
| `execDaemonWindowProcesses` | {'int': 4920} |
| `execDaemonWindowPssKb` | {'int': 4920} |
| `kind` | {'str': 4920} |
| `playwrightServerPssKb` | {'int': 4920} |
| `playwrightWorkerPssKb` | {'int': 4920} |
| `sandHostPssKb` | {'int': 4920} |
| `sessionSyncPssKb` | {'int': 4920} |
| `supervisorPssKb` | {'int': 4920} |
| `uaGovernorPssKb` | {'int': 4920} |
| `unrecognizedNodeProcesses` | {'int': 4920} |
| `unrecognizedNodePssKb` | {'int': 4920} |
| `webBotAuthPssKb` | {'int': 4920} |
| `windowRouterPssKb` | {'int': 4920} |
| `xfcePanelPssKb` | {'int': 4920} |
| `xvfbPssKb` | {'int': 4920} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1106} |
| `kind` | {'str': 1106} |
| `source` | {'str': 1106} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4920 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
