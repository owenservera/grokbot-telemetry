# sandbox_telemetry_parse — 2026-12-22 11:21:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7508138 lines=16286
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7326 |
| `process_role_sample` | 7326 |
| `store_fuse_start` | 1622 |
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
| `chromeBrowserPssKb` | {'int': 7326} |
| `chromeGpuPssKb` | {'int': 7326} |
| `chromeOtherPssKb` | {'int': 7326} |
| `chromeProcesses` | {'int': 7326} |
| `chromeProfiles` | {'int': 7326} |
| `chromeRendererMaxPssKb` | {'int': 7326} |
| `chromeRendererPssKb` | {'int': 7326} |
| `chromeRenderers` | {'int': 7326} |
| `chromeTabs` | {'int': 7326} |
| `chromeTabsProbedProfiles` | {'int': 7326} |
| `chromeUtilityPssKb` | {'int': 7326} |
| `desktopPssKb` | {'int': 7326} |
| `hostPssKb` | {'int': 7326} |
| `kind` | {'str': 7326} |
| `memAvailableKb` | {'int': 7326} |
| `memTotalKb` | {'int': 7326} |
| `otherPssKb` | {'int': 7326} |
| `processes` | {'int': 7326} |
| `pssFallbackProcesses` | {'int': 7326} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7326} |
| `boundedLogPssKb` | {'int': 7326} |
| `boxNodeOtherPssKb` | {'int': 7326} |
| `cookiePersistPssKb` | {'int': 7326} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7326} |
| `execDaemonWindowProcesses` | {'int': 7326} |
| `execDaemonWindowPssKb` | {'int': 7326} |
| `kind` | {'str': 7326} |
| `playwrightServerPssKb` | {'int': 7326} |
| `playwrightWorkerPssKb` | {'int': 7326} |
| `sandHostPssKb` | {'int': 7326} |
| `sessionSyncPssKb` | {'int': 7326} |
| `supervisorPssKb` | {'int': 7326} |
| `uaGovernorPssKb` | {'int': 7326} |
| `unrecognizedNodeProcesses` | {'int': 7326} |
| `unrecognizedNodePssKb` | {'int': 7326} |
| `webBotAuthPssKb` | {'int': 7326} |
| `windowRouterPssKb` | {'int': 7326} |
| `xfcePanelPssKb` | {'int': 7326} |
| `xvfbPssKb` | {'int': 7326} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1622} |
| `kind` | {'str': 1622} |
| `source` | {'str': 1622} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7326 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
