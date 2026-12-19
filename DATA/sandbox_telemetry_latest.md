# sandbox_telemetry_parse — 2026-12-19 06:30:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6552206 lines=14217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6392 |
| `process_role_sample` | 6392 |
| `store_fuse_start` | 1423 |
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
| `chromeBrowserPssKb` | {'int': 6392} |
| `chromeGpuPssKb` | {'int': 6392} |
| `chromeOtherPssKb` | {'int': 6392} |
| `chromeProcesses` | {'int': 6392} |
| `chromeProfiles` | {'int': 6392} |
| `chromeRendererMaxPssKb` | {'int': 6392} |
| `chromeRendererPssKb` | {'int': 6392} |
| `chromeRenderers` | {'int': 6392} |
| `chromeTabs` | {'int': 6392} |
| `chromeTabsProbedProfiles` | {'int': 6392} |
| `chromeUtilityPssKb` | {'int': 6392} |
| `desktopPssKb` | {'int': 6392} |
| `hostPssKb` | {'int': 6392} |
| `kind` | {'str': 6392} |
| `memAvailableKb` | {'int': 6392} |
| `memTotalKb` | {'int': 6392} |
| `otherPssKb` | {'int': 6392} |
| `processes` | {'int': 6392} |
| `pssFallbackProcesses` | {'int': 6392} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6392} |
| `boundedLogPssKb` | {'int': 6392} |
| `boxNodeOtherPssKb` | {'int': 6392} |
| `cookiePersistPssKb` | {'int': 6392} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6392} |
| `execDaemonWindowProcesses` | {'int': 6392} |
| `execDaemonWindowPssKb` | {'int': 6392} |
| `kind` | {'str': 6392} |
| `playwrightServerPssKb` | {'int': 6392} |
| `playwrightWorkerPssKb` | {'int': 6392} |
| `sandHostPssKb` | {'int': 6392} |
| `sessionSyncPssKb` | {'int': 6392} |
| `supervisorPssKb` | {'int': 6392} |
| `uaGovernorPssKb` | {'int': 6392} |
| `unrecognizedNodeProcesses` | {'int': 6392} |
| `unrecognizedNodePssKb` | {'int': 6392} |
| `webBotAuthPssKb` | {'int': 6392} |
| `windowRouterPssKb` | {'int': 6392} |
| `xfcePanelPssKb` | {'int': 6392} |
| `xvfbPssKb` | {'int': 6392} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1423} |
| `kind` | {'str': 1423} |
| `source` | {'str': 1423} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6392 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
