# sandbox_telemetry_parse — 2026-12-14 21:54:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1955678 lines=4311
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1909 |
| `process_role_sample` | 1909 |
| `store_fuse_start` | 485 |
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
| `chromeBrowserPssKb` | {'int': 1909} |
| `chromeGpuPssKb` | {'int': 1909} |
| `chromeOtherPssKb` | {'int': 1909} |
| `chromeProcesses` | {'int': 1909} |
| `chromeProfiles` | {'int': 1909} |
| `chromeRendererMaxPssKb` | {'int': 1909} |
| `chromeRendererPssKb` | {'int': 1909} |
| `chromeRenderers` | {'int': 1909} |
| `chromeTabs` | {'int': 1909} |
| `chromeTabsProbedProfiles` | {'int': 1909} |
| `chromeUtilityPssKb` | {'int': 1909} |
| `desktopPssKb` | {'int': 1909} |
| `hostPssKb` | {'int': 1909} |
| `kind` | {'str': 1909} |
| `memAvailableKb` | {'int': 1909} |
| `memTotalKb` | {'int': 1909} |
| `otherPssKb` | {'int': 1909} |
| `processes` | {'int': 1909} |
| `pssFallbackProcesses` | {'int': 1909} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1909} |
| `boundedLogPssKb` | {'int': 1909} |
| `boxNodeOtherPssKb` | {'int': 1909} |
| `cookiePersistPssKb` | {'int': 1909} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1909} |
| `execDaemonWindowProcesses` | {'int': 1909} |
| `execDaemonWindowPssKb` | {'int': 1909} |
| `kind` | {'str': 1909} |
| `playwrightServerPssKb` | {'int': 1909} |
| `playwrightWorkerPssKb` | {'int': 1909} |
| `sandHostPssKb` | {'int': 1909} |
| `sessionSyncPssKb` | {'int': 1909} |
| `supervisorPssKb` | {'int': 1909} |
| `uaGovernorPssKb` | {'int': 1909} |
| `unrecognizedNodeProcesses` | {'int': 1909} |
| `unrecognizedNodePssKb` | {'int': 1909} |
| `webBotAuthPssKb` | {'int': 1909} |
| `windowRouterPssKb` | {'int': 1909} |
| `xfcePanelPssKb` | {'int': 1909} |
| `xvfbPssKb` | {'int': 1909} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1909 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
