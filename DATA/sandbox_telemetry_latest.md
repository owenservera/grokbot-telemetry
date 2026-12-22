# sandbox_telemetry_parse — 2026-12-22 18:37:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7805460 lines=16932
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7615 |
| `process_role_sample` | 7615 |
| `store_fuse_start` | 1690 |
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
| `chromeBrowserPssKb` | {'int': 7615} |
| `chromeGpuPssKb` | {'int': 7615} |
| `chromeOtherPssKb` | {'int': 7615} |
| `chromeProcesses` | {'int': 7615} |
| `chromeProfiles` | {'int': 7615} |
| `chromeRendererMaxPssKb` | {'int': 7615} |
| `chromeRendererPssKb` | {'int': 7615} |
| `chromeRenderers` | {'int': 7615} |
| `chromeTabs` | {'int': 7615} |
| `chromeTabsProbedProfiles` | {'int': 7615} |
| `chromeUtilityPssKb` | {'int': 7615} |
| `desktopPssKb` | {'int': 7615} |
| `hostPssKb` | {'int': 7615} |
| `kind` | {'str': 7615} |
| `memAvailableKb` | {'int': 7615} |
| `memTotalKb` | {'int': 7615} |
| `otherPssKb` | {'int': 7615} |
| `processes` | {'int': 7615} |
| `pssFallbackProcesses` | {'int': 7615} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7615} |
| `boundedLogPssKb` | {'int': 7615} |
| `boxNodeOtherPssKb` | {'int': 7615} |
| `cookiePersistPssKb` | {'int': 7615} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7615} |
| `execDaemonWindowProcesses` | {'int': 7615} |
| `execDaemonWindowPssKb` | {'int': 7615} |
| `kind` | {'str': 7615} |
| `playwrightServerPssKb` | {'int': 7615} |
| `playwrightWorkerPssKb` | {'int': 7615} |
| `sandHostPssKb` | {'int': 7615} |
| `sessionSyncPssKb` | {'int': 7615} |
| `supervisorPssKb` | {'int': 7615} |
| `uaGovernorPssKb` | {'int': 7615} |
| `unrecognizedNodeProcesses` | {'int': 7615} |
| `unrecognizedNodePssKb` | {'int': 7615} |
| `webBotAuthPssKb` | {'int': 7615} |
| `windowRouterPssKb` | {'int': 7615} |
| `xfcePanelPssKb` | {'int': 7615} |
| `xvfbPssKb` | {'int': 7615} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1690} |
| `kind` | {'str': 1690} |
| `source` | {'str': 1690} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7615 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
