# sandbox_telemetry_parse — 2026-12-18 14:59:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5892623 lines=12783
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5747 |
| `process_role_sample` | 5747 |
| `store_fuse_start` | 1279 |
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
| `chromeBrowserPssKb` | {'int': 5747} |
| `chromeGpuPssKb` | {'int': 5747} |
| `chromeOtherPssKb` | {'int': 5747} |
| `chromeProcesses` | {'int': 5747} |
| `chromeProfiles` | {'int': 5747} |
| `chromeRendererMaxPssKb` | {'int': 5747} |
| `chromeRendererPssKb` | {'int': 5747} |
| `chromeRenderers` | {'int': 5747} |
| `chromeTabs` | {'int': 5747} |
| `chromeTabsProbedProfiles` | {'int': 5747} |
| `chromeUtilityPssKb` | {'int': 5747} |
| `desktopPssKb` | {'int': 5747} |
| `hostPssKb` | {'int': 5747} |
| `kind` | {'str': 5747} |
| `memAvailableKb` | {'int': 5747} |
| `memTotalKb` | {'int': 5747} |
| `otherPssKb` | {'int': 5747} |
| `processes` | {'int': 5747} |
| `pssFallbackProcesses` | {'int': 5747} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5747} |
| `boundedLogPssKb` | {'int': 5747} |
| `boxNodeOtherPssKb` | {'int': 5747} |
| `cookiePersistPssKb` | {'int': 5747} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5747} |
| `execDaemonWindowProcesses` | {'int': 5747} |
| `execDaemonWindowPssKb` | {'int': 5747} |
| `kind` | {'str': 5747} |
| `playwrightServerPssKb` | {'int': 5747} |
| `playwrightWorkerPssKb` | {'int': 5747} |
| `sandHostPssKb` | {'int': 5747} |
| `sessionSyncPssKb` | {'int': 5747} |
| `supervisorPssKb` | {'int': 5747} |
| `uaGovernorPssKb` | {'int': 5747} |
| `unrecognizedNodeProcesses` | {'int': 5747} |
| `unrecognizedNodePssKb` | {'int': 5747} |
| `webBotAuthPssKb` | {'int': 5747} |
| `windowRouterPssKb` | {'int': 5747} |
| `xfcePanelPssKb` | {'int': 5747} |
| `xvfbPssKb` | {'int': 5747} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1279} |
| `kind` | {'str': 1279} |
| `source` | {'str': 1279} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5747 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
