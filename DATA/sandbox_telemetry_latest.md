# sandbox_telemetry_parse — 2026-12-22 05:18:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7266588 lines=15759
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7091 |
| `process_role_sample` | 7091 |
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
| `chromeBrowserPssKb` | {'int': 7091} |
| `chromeGpuPssKb` | {'int': 7091} |
| `chromeOtherPssKb` | {'int': 7091} |
| `chromeProcesses` | {'int': 7091} |
| `chromeProfiles` | {'int': 7091} |
| `chromeRendererMaxPssKb` | {'int': 7091} |
| `chromeRendererPssKb` | {'int': 7091} |
| `chromeRenderers` | {'int': 7091} |
| `chromeTabs` | {'int': 7091} |
| `chromeTabsProbedProfiles` | {'int': 7091} |
| `chromeUtilityPssKb` | {'int': 7091} |
| `desktopPssKb` | {'int': 7091} |
| `hostPssKb` | {'int': 7091} |
| `kind` | {'str': 7091} |
| `memAvailableKb` | {'int': 7091} |
| `memTotalKb` | {'int': 7091} |
| `otherPssKb` | {'int': 7091} |
| `processes` | {'int': 7091} |
| `pssFallbackProcesses` | {'int': 7091} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7091} |
| `boundedLogPssKb` | {'int': 7091} |
| `boxNodeOtherPssKb` | {'int': 7091} |
| `cookiePersistPssKb` | {'int': 7091} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7091} |
| `execDaemonWindowProcesses` | {'int': 7091} |
| `execDaemonWindowPssKb` | {'int': 7091} |
| `kind` | {'str': 7091} |
| `playwrightServerPssKb` | {'int': 7091} |
| `playwrightWorkerPssKb` | {'int': 7091} |
| `sandHostPssKb` | {'int': 7091} |
| `sessionSyncPssKb` | {'int': 7091} |
| `supervisorPssKb` | {'int': 7091} |
| `uaGovernorPssKb` | {'int': 7091} |
| `unrecognizedNodeProcesses` | {'int': 7091} |
| `unrecognizedNodePssKb` | {'int': 7091} |
| `webBotAuthPssKb` | {'int': 7091} |
| `windowRouterPssKb` | {'int': 7091} |
| `xfcePanelPssKb` | {'int': 7091} |
| `xvfbPssKb` | {'int': 7091} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1565} |
| `kind` | {'str': 1565} |
| `source` | {'str': 1565} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7091 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
