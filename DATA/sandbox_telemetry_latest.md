# sandbox_telemetry_parse — 2026-12-22 12:43:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7563794 lines=16408
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7380 |
| `process_role_sample` | 7380 |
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
| `chromeBrowserPssKb` | {'int': 7380} |
| `chromeGpuPssKb` | {'int': 7380} |
| `chromeOtherPssKb` | {'int': 7380} |
| `chromeProcesses` | {'int': 7380} |
| `chromeProfiles` | {'int': 7380} |
| `chromeRendererMaxPssKb` | {'int': 7380} |
| `chromeRendererPssKb` | {'int': 7380} |
| `chromeRenderers` | {'int': 7380} |
| `chromeTabs` | {'int': 7380} |
| `chromeTabsProbedProfiles` | {'int': 7380} |
| `chromeUtilityPssKb` | {'int': 7380} |
| `desktopPssKb` | {'int': 7380} |
| `hostPssKb` | {'int': 7380} |
| `kind` | {'str': 7380} |
| `memAvailableKb` | {'int': 7380} |
| `memTotalKb` | {'int': 7380} |
| `otherPssKb` | {'int': 7380} |
| `processes` | {'int': 7380} |
| `pssFallbackProcesses` | {'int': 7380} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7380} |
| `boundedLogPssKb` | {'int': 7380} |
| `boxNodeOtherPssKb` | {'int': 7380} |
| `cookiePersistPssKb` | {'int': 7380} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7380} |
| `execDaemonWindowProcesses` | {'int': 7380} |
| `execDaemonWindowPssKb` | {'int': 7380} |
| `kind` | {'str': 7380} |
| `playwrightServerPssKb` | {'int': 7380} |
| `playwrightWorkerPssKb` | {'int': 7380} |
| `sandHostPssKb` | {'int': 7380} |
| `sessionSyncPssKb` | {'int': 7380} |
| `supervisorPssKb` | {'int': 7380} |
| `uaGovernorPssKb` | {'int': 7380} |
| `unrecognizedNodeProcesses` | {'int': 7380} |
| `unrecognizedNodePssKb` | {'int': 7380} |
| `webBotAuthPssKb` | {'int': 7380} |
| `windowRouterPssKb` | {'int': 7380} |
| `xfcePanelPssKb` | {'int': 7380} |
| `xvfbPssKb` | {'int': 7380} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1636} |
| `kind` | {'str': 1636} |
| `source` | {'str': 1636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7380 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
