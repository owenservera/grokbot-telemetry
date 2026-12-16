# sandbox_telemetry_parse — 2026-12-16 15:08:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3743040 lines=8171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3649 |
| `process_role_sample` | 3649 |
| `store_fuse_start` | 863 |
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
| `chromeBrowserPssKb` | {'int': 3649} |
| `chromeGpuPssKb` | {'int': 3649} |
| `chromeOtherPssKb` | {'int': 3649} |
| `chromeProcesses` | {'int': 3649} |
| `chromeProfiles` | {'int': 3649} |
| `chromeRendererMaxPssKb` | {'int': 3649} |
| `chromeRendererPssKb` | {'int': 3649} |
| `chromeRenderers` | {'int': 3649} |
| `chromeTabs` | {'int': 3649} |
| `chromeTabsProbedProfiles` | {'int': 3649} |
| `chromeUtilityPssKb` | {'int': 3649} |
| `desktopPssKb` | {'int': 3649} |
| `hostPssKb` | {'int': 3649} |
| `kind` | {'str': 3649} |
| `memAvailableKb` | {'int': 3649} |
| `memTotalKb` | {'int': 3649} |
| `otherPssKb` | {'int': 3649} |
| `processes` | {'int': 3649} |
| `pssFallbackProcesses` | {'int': 3649} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3649} |
| `boundedLogPssKb` | {'int': 3649} |
| `boxNodeOtherPssKb` | {'int': 3649} |
| `cookiePersistPssKb` | {'int': 3649} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3649} |
| `execDaemonWindowProcesses` | {'int': 3649} |
| `execDaemonWindowPssKb` | {'int': 3649} |
| `kind` | {'str': 3649} |
| `playwrightServerPssKb` | {'int': 3649} |
| `playwrightWorkerPssKb` | {'int': 3649} |
| `sandHostPssKb` | {'int': 3649} |
| `sessionSyncPssKb` | {'int': 3649} |
| `supervisorPssKb` | {'int': 3649} |
| `uaGovernorPssKb` | {'int': 3649} |
| `unrecognizedNodeProcesses` | {'int': 3649} |
| `unrecognizedNodePssKb` | {'int': 3649} |
| `webBotAuthPssKb` | {'int': 3649} |
| `windowRouterPssKb` | {'int': 3649} |
| `xfcePanelPssKb` | {'int': 3649} |
| `xvfbPssKb` | {'int': 3649} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 863} |
| `kind` | {'str': 863} |
| `source` | {'str': 863} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3649 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
