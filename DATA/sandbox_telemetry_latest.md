# sandbox_telemetry_parse — 2026-12-15 14:33:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2674847 lines=5871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2609 |
| `process_role_sample` | 2609 |
| `store_fuse_start` | 645 |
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
| `chromeBrowserPssKb` | {'int': 2609} |
| `chromeGpuPssKb` | {'int': 2609} |
| `chromeOtherPssKb` | {'int': 2609} |
| `chromeProcesses` | {'int': 2609} |
| `chromeProfiles` | {'int': 2609} |
| `chromeRendererMaxPssKb` | {'int': 2609} |
| `chromeRendererPssKb` | {'int': 2609} |
| `chromeRenderers` | {'int': 2609} |
| `chromeTabs` | {'int': 2609} |
| `chromeTabsProbedProfiles` | {'int': 2609} |
| `chromeUtilityPssKb` | {'int': 2609} |
| `desktopPssKb` | {'int': 2609} |
| `hostPssKb` | {'int': 2609} |
| `kind` | {'str': 2609} |
| `memAvailableKb` | {'int': 2609} |
| `memTotalKb` | {'int': 2609} |
| `otherPssKb` | {'int': 2609} |
| `processes` | {'int': 2609} |
| `pssFallbackProcesses` | {'int': 2609} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2609} |
| `boundedLogPssKb` | {'int': 2609} |
| `boxNodeOtherPssKb` | {'int': 2609} |
| `cookiePersistPssKb` | {'int': 2609} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2609} |
| `execDaemonWindowProcesses` | {'int': 2609} |
| `execDaemonWindowPssKb` | {'int': 2609} |
| `kind` | {'str': 2609} |
| `playwrightServerPssKb` | {'int': 2609} |
| `playwrightWorkerPssKb` | {'int': 2609} |
| `sandHostPssKb` | {'int': 2609} |
| `sessionSyncPssKb` | {'int': 2609} |
| `supervisorPssKb` | {'int': 2609} |
| `uaGovernorPssKb` | {'int': 2609} |
| `unrecognizedNodeProcesses` | {'int': 2609} |
| `unrecognizedNodePssKb` | {'int': 2609} |
| `webBotAuthPssKb` | {'int': 2609} |
| `windowRouterPssKb` | {'int': 2609} |
| `xfcePanelPssKb` | {'int': 2609} |
| `xvfbPssKb` | {'int': 2609} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 645} |
| `kind` | {'str': 645} |
| `source` | {'str': 645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2609 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
