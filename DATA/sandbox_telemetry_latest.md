# sandbox_telemetry_parse — 2026-12-16 13:09:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3650895 lines=7976
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3559 |
| `process_role_sample` | 3559 |
| `store_fuse_start` | 848 |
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
| `chromeBrowserPssKb` | {'int': 3559} |
| `chromeGpuPssKb` | {'int': 3559} |
| `chromeOtherPssKb` | {'int': 3559} |
| `chromeProcesses` | {'int': 3559} |
| `chromeProfiles` | {'int': 3559} |
| `chromeRendererMaxPssKb` | {'int': 3559} |
| `chromeRendererPssKb` | {'int': 3559} |
| `chromeRenderers` | {'int': 3559} |
| `chromeTabs` | {'int': 3559} |
| `chromeTabsProbedProfiles` | {'int': 3559} |
| `chromeUtilityPssKb` | {'int': 3559} |
| `desktopPssKb` | {'int': 3559} |
| `hostPssKb` | {'int': 3559} |
| `kind` | {'str': 3559} |
| `memAvailableKb` | {'int': 3559} |
| `memTotalKb` | {'int': 3559} |
| `otherPssKb` | {'int': 3559} |
| `processes` | {'int': 3559} |
| `pssFallbackProcesses` | {'int': 3559} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3559} |
| `boundedLogPssKb` | {'int': 3559} |
| `boxNodeOtherPssKb` | {'int': 3559} |
| `cookiePersistPssKb` | {'int': 3559} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3559} |
| `execDaemonWindowProcesses` | {'int': 3559} |
| `execDaemonWindowPssKb` | {'int': 3559} |
| `kind` | {'str': 3559} |
| `playwrightServerPssKb` | {'int': 3559} |
| `playwrightWorkerPssKb` | {'int': 3559} |
| `sandHostPssKb` | {'int': 3559} |
| `sessionSyncPssKb` | {'int': 3559} |
| `supervisorPssKb` | {'int': 3559} |
| `uaGovernorPssKb` | {'int': 3559} |
| `unrecognizedNodeProcesses` | {'int': 3559} |
| `unrecognizedNodePssKb` | {'int': 3559} |
| `webBotAuthPssKb` | {'int': 3559} |
| `windowRouterPssKb` | {'int': 3559} |
| `xfcePanelPssKb` | {'int': 3559} |
| `xvfbPssKb` | {'int': 3559} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 848} |
| `kind` | {'str': 848} |
| `source` | {'str': 848} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3559 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
