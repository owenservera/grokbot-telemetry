# sandbox_telemetry_parse — 2026-12-22 15:58:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7699282 lines=16699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7512 |
| `process_role_sample` | 7512 |
| `store_fuse_start` | 1663 |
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
| `chromeBrowserPssKb` | {'int': 7512} |
| `chromeGpuPssKb` | {'int': 7512} |
| `chromeOtherPssKb` | {'int': 7512} |
| `chromeProcesses` | {'int': 7512} |
| `chromeProfiles` | {'int': 7512} |
| `chromeRendererMaxPssKb` | {'int': 7512} |
| `chromeRendererPssKb` | {'int': 7512} |
| `chromeRenderers` | {'int': 7512} |
| `chromeTabs` | {'int': 7512} |
| `chromeTabsProbedProfiles` | {'int': 7512} |
| `chromeUtilityPssKb` | {'int': 7512} |
| `desktopPssKb` | {'int': 7512} |
| `hostPssKb` | {'int': 7512} |
| `kind` | {'str': 7512} |
| `memAvailableKb` | {'int': 7512} |
| `memTotalKb` | {'int': 7512} |
| `otherPssKb` | {'int': 7512} |
| `processes` | {'int': 7512} |
| `pssFallbackProcesses` | {'int': 7512} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7512} |
| `boundedLogPssKb` | {'int': 7512} |
| `boxNodeOtherPssKb` | {'int': 7512} |
| `cookiePersistPssKb` | {'int': 7512} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7512} |
| `execDaemonWindowProcesses` | {'int': 7512} |
| `execDaemonWindowPssKb` | {'int': 7512} |
| `kind` | {'str': 7512} |
| `playwrightServerPssKb` | {'int': 7512} |
| `playwrightWorkerPssKb` | {'int': 7512} |
| `sandHostPssKb` | {'int': 7512} |
| `sessionSyncPssKb` | {'int': 7512} |
| `supervisorPssKb` | {'int': 7512} |
| `uaGovernorPssKb` | {'int': 7512} |
| `unrecognizedNodeProcesses` | {'int': 7512} |
| `unrecognizedNodePssKb` | {'int': 7512} |
| `webBotAuthPssKb` | {'int': 7512} |
| `windowRouterPssKb` | {'int': 7512} |
| `xfcePanelPssKb` | {'int': 7512} |
| `xvfbPssKb` | {'int': 7512} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1663} |
| `kind` | {'str': 1663} |
| `source` | {'str': 1663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7512 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
