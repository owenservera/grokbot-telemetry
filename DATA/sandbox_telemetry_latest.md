# sandbox_telemetry_parse — 2026-12-22 05:16:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7264576 lines=15755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7089 |
| `process_role_sample` | 7089 |
| `store_fuse_start` | 1565 |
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
| `chromeBrowserPssKb` | {'int': 7089} |
| `chromeGpuPssKb` | {'int': 7089} |
| `chromeOtherPssKb` | {'int': 7089} |
| `chromeProcesses` | {'int': 7089} |
| `chromeProfiles` | {'int': 7089} |
| `chromeRendererMaxPssKb` | {'int': 7089} |
| `chromeRendererPssKb` | {'int': 7089} |
| `chromeRenderers` | {'int': 7089} |
| `chromeTabs` | {'int': 7089} |
| `chromeTabsProbedProfiles` | {'int': 7089} |
| `chromeUtilityPssKb` | {'int': 7089} |
| `desktopPssKb` | {'int': 7089} |
| `hostPssKb` | {'int': 7089} |
| `kind` | {'str': 7089} |
| `memAvailableKb` | {'int': 7089} |
| `memTotalKb` | {'int': 7089} |
| `otherPssKb` | {'int': 7089} |
| `processes` | {'int': 7089} |
| `pssFallbackProcesses` | {'int': 7089} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7089} |
| `boundedLogPssKb` | {'int': 7089} |
| `boxNodeOtherPssKb` | {'int': 7089} |
| `cookiePersistPssKb` | {'int': 7089} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7089} |
| `execDaemonWindowProcesses` | {'int': 7089} |
| `execDaemonWindowPssKb` | {'int': 7089} |
| `kind` | {'str': 7089} |
| `playwrightServerPssKb` | {'int': 7089} |
| `playwrightWorkerPssKb` | {'int': 7089} |
| `sandHostPssKb` | {'int': 7089} |
| `sessionSyncPssKb` | {'int': 7089} |
| `supervisorPssKb` | {'int': 7089} |
| `uaGovernorPssKb` | {'int': 7089} |
| `unrecognizedNodeProcesses` | {'int': 7089} |
| `unrecognizedNodePssKb` | {'int': 7089} |
| `webBotAuthPssKb` | {'int': 7089} |
| `windowRouterPssKb` | {'int': 7089} |
| `xfcePanelPssKb` | {'int': 7089} |
| `xvfbPssKb` | {'int': 7089} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1565} |
| `kind` | {'str': 1565} |
| `source` | {'str': 1565} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7089 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
