# sandbox_telemetry_parse — 2026-12-14 18:53:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1835236 lines=4047
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1792 |
| `process_role_sample` | 1792 |
| `store_fuse_start` | 455 |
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
| `chromeBrowserPssKb` | {'int': 1792} |
| `chromeGpuPssKb` | {'int': 1792} |
| `chromeOtherPssKb` | {'int': 1792} |
| `chromeProcesses` | {'int': 1792} |
| `chromeProfiles` | {'int': 1792} |
| `chromeRendererMaxPssKb` | {'int': 1792} |
| `chromeRendererPssKb` | {'int': 1792} |
| `chromeRenderers` | {'int': 1792} |
| `chromeTabs` | {'int': 1792} |
| `chromeTabsProbedProfiles` | {'int': 1792} |
| `chromeUtilityPssKb` | {'int': 1792} |
| `desktopPssKb` | {'int': 1792} |
| `hostPssKb` | {'int': 1792} |
| `kind` | {'str': 1792} |
| `memAvailableKb` | {'int': 1792} |
| `memTotalKb` | {'int': 1792} |
| `otherPssKb` | {'int': 1792} |
| `processes` | {'int': 1792} |
| `pssFallbackProcesses` | {'int': 1792} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1792} |
| `boundedLogPssKb` | {'int': 1792} |
| `boxNodeOtherPssKb` | {'int': 1792} |
| `cookiePersistPssKb` | {'int': 1792} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1792} |
| `execDaemonWindowProcesses` | {'int': 1792} |
| `execDaemonWindowPssKb` | {'int': 1792} |
| `kind` | {'str': 1792} |
| `playwrightServerPssKb` | {'int': 1792} |
| `playwrightWorkerPssKb` | {'int': 1792} |
| `sandHostPssKb` | {'int': 1792} |
| `sessionSyncPssKb` | {'int': 1792} |
| `supervisorPssKb` | {'int': 1792} |
| `uaGovernorPssKb` | {'int': 1792} |
| `unrecognizedNodeProcesses` | {'int': 1792} |
| `unrecognizedNodePssKb` | {'int': 1792} |
| `webBotAuthPssKb` | {'int': 1792} |
| `windowRouterPssKb` | {'int': 1792} |
| `xfcePanelPssKb` | {'int': 1792} |
| `xvfbPssKb` | {'int': 1792} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 455} |
| `kind` | {'str': 455} |
| `source` | {'str': 455} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1792 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
