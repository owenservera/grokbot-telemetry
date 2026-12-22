# sandbox_telemetry_parse — 2026-12-22 07:24:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7355721 lines=15953
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7178 |
| `process_role_sample` | 7178 |
| `store_fuse_start` | 1585 |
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
| `chromeBrowserPssKb` | {'int': 7178} |
| `chromeGpuPssKb` | {'int': 7178} |
| `chromeOtherPssKb` | {'int': 7178} |
| `chromeProcesses` | {'int': 7178} |
| `chromeProfiles` | {'int': 7178} |
| `chromeRendererMaxPssKb` | {'int': 7178} |
| `chromeRendererPssKb` | {'int': 7178} |
| `chromeRenderers` | {'int': 7178} |
| `chromeTabs` | {'int': 7178} |
| `chromeTabsProbedProfiles` | {'int': 7178} |
| `chromeUtilityPssKb` | {'int': 7178} |
| `desktopPssKb` | {'int': 7178} |
| `hostPssKb` | {'int': 7178} |
| `kind` | {'str': 7178} |
| `memAvailableKb` | {'int': 7178} |
| `memTotalKb` | {'int': 7178} |
| `otherPssKb` | {'int': 7178} |
| `processes` | {'int': 7178} |
| `pssFallbackProcesses` | {'int': 7178} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7178} |
| `boundedLogPssKb` | {'int': 7178} |
| `boxNodeOtherPssKb` | {'int': 7178} |
| `cookiePersistPssKb` | {'int': 7178} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7178} |
| `execDaemonWindowProcesses` | {'int': 7178} |
| `execDaemonWindowPssKb` | {'int': 7178} |
| `kind` | {'str': 7178} |
| `playwrightServerPssKb` | {'int': 7178} |
| `playwrightWorkerPssKb` | {'int': 7178} |
| `sandHostPssKb` | {'int': 7178} |
| `sessionSyncPssKb` | {'int': 7178} |
| `supervisorPssKb` | {'int': 7178} |
| `uaGovernorPssKb` | {'int': 7178} |
| `unrecognizedNodeProcesses` | {'int': 7178} |
| `unrecognizedNodePssKb` | {'int': 7178} |
| `webBotAuthPssKb` | {'int': 7178} |
| `windowRouterPssKb` | {'int': 7178} |
| `xfcePanelPssKb` | {'int': 7178} |
| `xvfbPssKb` | {'int': 7178} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1585} |
| `kind` | {'str': 1585} |
| `source` | {'str': 1585} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7178 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
