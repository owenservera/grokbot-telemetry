# sandbox_telemetry_parse — 2026-12-18 10:45:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5731341 lines=12425
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5590 |
| `process_role_sample` | 5590 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5590} |
| `chromeGpuPssKb` | {'int': 5590} |
| `chromeOtherPssKb` | {'int': 5590} |
| `chromeProcesses` | {'int': 5590} |
| `chromeProfiles` | {'int': 5590} |
| `chromeRendererMaxPssKb` | {'int': 5590} |
| `chromeRendererPssKb` | {'int': 5590} |
| `chromeRenderers` | {'int': 5590} |
| `chromeTabs` | {'int': 5590} |
| `chromeTabsProbedProfiles` | {'int': 5590} |
| `chromeUtilityPssKb` | {'int': 5590} |
| `desktopPssKb` | {'int': 5590} |
| `hostPssKb` | {'int': 5590} |
| `kind` | {'str': 5590} |
| `memAvailableKb` | {'int': 5590} |
| `memTotalKb` | {'int': 5590} |
| `otherPssKb` | {'int': 5590} |
| `processes` | {'int': 5590} |
| `pssFallbackProcesses` | {'int': 5590} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5590} |
| `boundedLogPssKb` | {'int': 5590} |
| `boxNodeOtherPssKb` | {'int': 5590} |
| `cookiePersistPssKb` | {'int': 5590} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5590} |
| `execDaemonWindowProcesses` | {'int': 5590} |
| `execDaemonWindowPssKb` | {'int': 5590} |
| `kind` | {'str': 5590} |
| `playwrightServerPssKb` | {'int': 5590} |
| `playwrightWorkerPssKb` | {'int': 5590} |
| `sandHostPssKb` | {'int': 5590} |
| `sessionSyncPssKb` | {'int': 5590} |
| `supervisorPssKb` | {'int': 5590} |
| `uaGovernorPssKb` | {'int': 5590} |
| `unrecognizedNodeProcesses` | {'int': 5590} |
| `unrecognizedNodePssKb` | {'int': 5590} |
| `webBotAuthPssKb` | {'int': 5590} |
| `windowRouterPssKb` | {'int': 5590} |
| `xfcePanelPssKb` | {'int': 5590} |
| `xvfbPssKb` | {'int': 5590} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5590 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
