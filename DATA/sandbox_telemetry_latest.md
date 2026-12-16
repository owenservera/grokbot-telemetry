# sandbox_telemetry_parse — 2026-12-16 23:34:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4140222 lines=9011
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4037 |
| `process_role_sample` | 4037 |
| `store_fuse_start` | 927 |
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
| `chromeBrowserPssKb` | {'int': 4037} |
| `chromeGpuPssKb` | {'int': 4037} |
| `chromeOtherPssKb` | {'int': 4037} |
| `chromeProcesses` | {'int': 4037} |
| `chromeProfiles` | {'int': 4037} |
| `chromeRendererMaxPssKb` | {'int': 4037} |
| `chromeRendererPssKb` | {'int': 4037} |
| `chromeRenderers` | {'int': 4037} |
| `chromeTabs` | {'int': 4037} |
| `chromeTabsProbedProfiles` | {'int': 4037} |
| `chromeUtilityPssKb` | {'int': 4037} |
| `desktopPssKb` | {'int': 4037} |
| `hostPssKb` | {'int': 4037} |
| `kind` | {'str': 4037} |
| `memAvailableKb` | {'int': 4037} |
| `memTotalKb` | {'int': 4037} |
| `otherPssKb` | {'int': 4037} |
| `processes` | {'int': 4037} |
| `pssFallbackProcesses` | {'int': 4037} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4037} |
| `boundedLogPssKb` | {'int': 4037} |
| `boxNodeOtherPssKb` | {'int': 4037} |
| `cookiePersistPssKb` | {'int': 4037} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4037} |
| `execDaemonWindowProcesses` | {'int': 4037} |
| `execDaemonWindowPssKb` | {'int': 4037} |
| `kind` | {'str': 4037} |
| `playwrightServerPssKb` | {'int': 4037} |
| `playwrightWorkerPssKb` | {'int': 4037} |
| `sandHostPssKb` | {'int': 4037} |
| `sessionSyncPssKb` | {'int': 4037} |
| `supervisorPssKb` | {'int': 4037} |
| `uaGovernorPssKb` | {'int': 4037} |
| `unrecognizedNodeProcesses` | {'int': 4037} |
| `unrecognizedNodePssKb` | {'int': 4037} |
| `webBotAuthPssKb` | {'int': 4037} |
| `windowRouterPssKb` | {'int': 4037} |
| `xfcePanelPssKb` | {'int': 4037} |
| `xvfbPssKb` | {'int': 4037} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 927} |
| `kind` | {'str': 927} |
| `source` | {'str': 927} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4037 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
