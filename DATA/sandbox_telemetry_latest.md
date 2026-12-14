# sandbox_telemetry_parse — 2026-12-14 18:10:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1807428 lines=3986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1765 |
| `process_role_sample` | 1765 |
| `store_fuse_start` | 448 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1765} |
| `chromeGpuPssKb` | {'int': 1765} |
| `chromeOtherPssKb` | {'int': 1765} |
| `chromeProcesses` | {'int': 1765} |
| `chromeProfiles` | {'int': 1765} |
| `chromeRendererMaxPssKb` | {'int': 1765} |
| `chromeRendererPssKb` | {'int': 1765} |
| `chromeRenderers` | {'int': 1765} |
| `chromeTabs` | {'int': 1765} |
| `chromeTabsProbedProfiles` | {'int': 1765} |
| `chromeUtilityPssKb` | {'int': 1765} |
| `desktopPssKb` | {'int': 1765} |
| `hostPssKb` | {'int': 1765} |
| `kind` | {'str': 1765} |
| `memAvailableKb` | {'int': 1765} |
| `memTotalKb` | {'int': 1765} |
| `otherPssKb` | {'int': 1765} |
| `processes` | {'int': 1765} |
| `pssFallbackProcesses` | {'int': 1765} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1765} |
| `boundedLogPssKb` | {'int': 1765} |
| `boxNodeOtherPssKb` | {'int': 1765} |
| `cookiePersistPssKb` | {'int': 1765} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1765} |
| `execDaemonWindowProcesses` | {'int': 1765} |
| `execDaemonWindowPssKb` | {'int': 1765} |
| `kind` | {'str': 1765} |
| `playwrightServerPssKb` | {'int': 1765} |
| `playwrightWorkerPssKb` | {'int': 1765} |
| `sandHostPssKb` | {'int': 1765} |
| `sessionSyncPssKb` | {'int': 1765} |
| `supervisorPssKb` | {'int': 1765} |
| `uaGovernorPssKb` | {'int': 1765} |
| `unrecognizedNodeProcesses` | {'int': 1765} |
| `unrecognizedNodePssKb` | {'int': 1765} |
| `webBotAuthPssKb` | {'int': 1765} |
| `windowRouterPssKb` | {'int': 1765} |
| `xfcePanelPssKb` | {'int': 1765} |
| `xvfbPssKb` | {'int': 1765} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 448} |
| `kind` | {'str': 448} |
| `source` | {'str': 448} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1765 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
