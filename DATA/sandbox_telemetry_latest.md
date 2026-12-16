# sandbox_telemetry_parse — 2026-12-16 12:52:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3638461 lines=7948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3547 |
| `process_role_sample` | 3547 |
| `store_fuse_start` | 844 |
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
| `chromeBrowserPssKb` | {'int': 3547} |
| `chromeGpuPssKb` | {'int': 3547} |
| `chromeOtherPssKb` | {'int': 3547} |
| `chromeProcesses` | {'int': 3547} |
| `chromeProfiles` | {'int': 3547} |
| `chromeRendererMaxPssKb` | {'int': 3547} |
| `chromeRendererPssKb` | {'int': 3547} |
| `chromeRenderers` | {'int': 3547} |
| `chromeTabs` | {'int': 3547} |
| `chromeTabsProbedProfiles` | {'int': 3547} |
| `chromeUtilityPssKb` | {'int': 3547} |
| `desktopPssKb` | {'int': 3547} |
| `hostPssKb` | {'int': 3547} |
| `kind` | {'str': 3547} |
| `memAvailableKb` | {'int': 3547} |
| `memTotalKb` | {'int': 3547} |
| `otherPssKb` | {'int': 3547} |
| `processes` | {'int': 3547} |
| `pssFallbackProcesses` | {'int': 3547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3547} |
| `boundedLogPssKb` | {'int': 3547} |
| `boxNodeOtherPssKb` | {'int': 3547} |
| `cookiePersistPssKb` | {'int': 3547} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3547} |
| `execDaemonWindowProcesses` | {'int': 3547} |
| `execDaemonWindowPssKb` | {'int': 3547} |
| `kind` | {'str': 3547} |
| `playwrightServerPssKb` | {'int': 3547} |
| `playwrightWorkerPssKb` | {'int': 3547} |
| `sandHostPssKb` | {'int': 3547} |
| `sessionSyncPssKb` | {'int': 3547} |
| `supervisorPssKb` | {'int': 3547} |
| `uaGovernorPssKb` | {'int': 3547} |
| `unrecognizedNodeProcesses` | {'int': 3547} |
| `unrecognizedNodePssKb` | {'int': 3547} |
| `webBotAuthPssKb` | {'int': 3547} |
| `windowRouterPssKb` | {'int': 3547} |
| `xfcePanelPssKb` | {'int': 3547} |
| `xvfbPssKb` | {'int': 3547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 844} |
| `kind` | {'str': 844} |
| `source` | {'str': 844} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
