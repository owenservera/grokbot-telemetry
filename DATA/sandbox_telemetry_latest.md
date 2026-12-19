# sandbox_telemetry_parse — 2026-12-19 02:31:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6384504 lines=13852
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6228 |
| `process_role_sample` | 6228 |
| `store_fuse_start` | 1386 |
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
| `chromeBrowserPssKb` | {'int': 6228} |
| `chromeGpuPssKb` | {'int': 6228} |
| `chromeOtherPssKb` | {'int': 6228} |
| `chromeProcesses` | {'int': 6228} |
| `chromeProfiles` | {'int': 6228} |
| `chromeRendererMaxPssKb` | {'int': 6228} |
| `chromeRendererPssKb` | {'int': 6228} |
| `chromeRenderers` | {'int': 6228} |
| `chromeTabs` | {'int': 6228} |
| `chromeTabsProbedProfiles` | {'int': 6228} |
| `chromeUtilityPssKb` | {'int': 6228} |
| `desktopPssKb` | {'int': 6228} |
| `hostPssKb` | {'int': 6228} |
| `kind` | {'str': 6228} |
| `memAvailableKb` | {'int': 6228} |
| `memTotalKb` | {'int': 6228} |
| `otherPssKb` | {'int': 6228} |
| `processes` | {'int': 6228} |
| `pssFallbackProcesses` | {'int': 6228} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6228} |
| `boundedLogPssKb` | {'int': 6228} |
| `boxNodeOtherPssKb` | {'int': 6228} |
| `cookiePersistPssKb` | {'int': 6228} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6228} |
| `execDaemonWindowProcesses` | {'int': 6228} |
| `execDaemonWindowPssKb` | {'int': 6228} |
| `kind` | {'str': 6228} |
| `playwrightServerPssKb` | {'int': 6228} |
| `playwrightWorkerPssKb` | {'int': 6228} |
| `sandHostPssKb` | {'int': 6228} |
| `sessionSyncPssKb` | {'int': 6228} |
| `supervisorPssKb` | {'int': 6228} |
| `uaGovernorPssKb` | {'int': 6228} |
| `unrecognizedNodeProcesses` | {'int': 6228} |
| `unrecognizedNodePssKb` | {'int': 6228} |
| `webBotAuthPssKb` | {'int': 6228} |
| `windowRouterPssKb` | {'int': 6228} |
| `xfcePanelPssKb` | {'int': 6228} |
| `xvfbPssKb` | {'int': 6228} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1386} |
| `kind` | {'str': 1386} |
| `source` | {'str': 1386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6228 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
