# sandbox_telemetry_parse — 2026-12-22 12:37:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7557728 lines=16396
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7374 |
| `process_role_sample` | 7374 |
| `store_fuse_start` | 1636 |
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
| `chromeBrowserPssKb` | {'int': 7374} |
| `chromeGpuPssKb` | {'int': 7374} |
| `chromeOtherPssKb` | {'int': 7374} |
| `chromeProcesses` | {'int': 7374} |
| `chromeProfiles` | {'int': 7374} |
| `chromeRendererMaxPssKb` | {'int': 7374} |
| `chromeRendererPssKb` | {'int': 7374} |
| `chromeRenderers` | {'int': 7374} |
| `chromeTabs` | {'int': 7374} |
| `chromeTabsProbedProfiles` | {'int': 7374} |
| `chromeUtilityPssKb` | {'int': 7374} |
| `desktopPssKb` | {'int': 7374} |
| `hostPssKb` | {'int': 7374} |
| `kind` | {'str': 7374} |
| `memAvailableKb` | {'int': 7374} |
| `memTotalKb` | {'int': 7374} |
| `otherPssKb` | {'int': 7374} |
| `processes` | {'int': 7374} |
| `pssFallbackProcesses` | {'int': 7374} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7374} |
| `boundedLogPssKb` | {'int': 7374} |
| `boxNodeOtherPssKb` | {'int': 7374} |
| `cookiePersistPssKb` | {'int': 7374} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7374} |
| `execDaemonWindowProcesses` | {'int': 7374} |
| `execDaemonWindowPssKb` | {'int': 7374} |
| `kind` | {'str': 7374} |
| `playwrightServerPssKb` | {'int': 7374} |
| `playwrightWorkerPssKb` | {'int': 7374} |
| `sandHostPssKb` | {'int': 7374} |
| `sessionSyncPssKb` | {'int': 7374} |
| `supervisorPssKb` | {'int': 7374} |
| `uaGovernorPssKb` | {'int': 7374} |
| `unrecognizedNodeProcesses` | {'int': 7374} |
| `unrecognizedNodePssKb` | {'int': 7374} |
| `webBotAuthPssKb` | {'int': 7374} |
| `windowRouterPssKb` | {'int': 7374} |
| `xfcePanelPssKb` | {'int': 7374} |
| `xvfbPssKb` | {'int': 7374} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1636} |
| `kind` | {'str': 1636} |
| `source` | {'str': 1636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7374 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
