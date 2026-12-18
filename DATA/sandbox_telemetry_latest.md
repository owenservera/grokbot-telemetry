# sandbox_telemetry_parse — 2026-12-18 08:20:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5618608 lines=12189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5479 |
| `process_role_sample` | 5479 |
| `store_fuse_start` | 1221 |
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
| `chromeBrowserPssKb` | {'int': 5479} |
| `chromeGpuPssKb` | {'int': 5479} |
| `chromeOtherPssKb` | {'int': 5479} |
| `chromeProcesses` | {'int': 5479} |
| `chromeProfiles` | {'int': 5479} |
| `chromeRendererMaxPssKb` | {'int': 5479} |
| `chromeRendererPssKb` | {'int': 5479} |
| `chromeRenderers` | {'int': 5479} |
| `chromeTabs` | {'int': 5479} |
| `chromeTabsProbedProfiles` | {'int': 5479} |
| `chromeUtilityPssKb` | {'int': 5479} |
| `desktopPssKb` | {'int': 5479} |
| `hostPssKb` | {'int': 5479} |
| `kind` | {'str': 5479} |
| `memAvailableKb` | {'int': 5479} |
| `memTotalKb` | {'int': 5479} |
| `otherPssKb` | {'int': 5479} |
| `processes` | {'int': 5479} |
| `pssFallbackProcesses` | {'int': 5479} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5479} |
| `boundedLogPssKb` | {'int': 5479} |
| `boxNodeOtherPssKb` | {'int': 5479} |
| `cookiePersistPssKb` | {'int': 5479} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5479} |
| `execDaemonWindowProcesses` | {'int': 5479} |
| `execDaemonWindowPssKb` | {'int': 5479} |
| `kind` | {'str': 5479} |
| `playwrightServerPssKb` | {'int': 5479} |
| `playwrightWorkerPssKb` | {'int': 5479} |
| `sandHostPssKb` | {'int': 5479} |
| `sessionSyncPssKb` | {'int': 5479} |
| `supervisorPssKb` | {'int': 5479} |
| `uaGovernorPssKb` | {'int': 5479} |
| `unrecognizedNodeProcesses` | {'int': 5479} |
| `unrecognizedNodePssKb` | {'int': 5479} |
| `webBotAuthPssKb` | {'int': 5479} |
| `windowRouterPssKb` | {'int': 5479} |
| `xfcePanelPssKb` | {'int': 5479} |
| `xvfbPssKb` | {'int': 5479} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1221} |
| `kind` | {'str': 1221} |
| `source` | {'str': 1221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5479 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
