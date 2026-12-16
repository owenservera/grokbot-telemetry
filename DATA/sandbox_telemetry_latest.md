# sandbox_telemetry_parse — 2026-12-16 21:50:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4056320 lines=8834
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3955 |
| `process_role_sample` | 3955 |
| `store_fuse_start` | 914 |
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
| `chromeBrowserPssKb` | {'int': 3955} |
| `chromeGpuPssKb` | {'int': 3955} |
| `chromeOtherPssKb` | {'int': 3955} |
| `chromeProcesses` | {'int': 3955} |
| `chromeProfiles` | {'int': 3955} |
| `chromeRendererMaxPssKb` | {'int': 3955} |
| `chromeRendererPssKb` | {'int': 3955} |
| `chromeRenderers` | {'int': 3955} |
| `chromeTabs` | {'int': 3955} |
| `chromeTabsProbedProfiles` | {'int': 3955} |
| `chromeUtilityPssKb` | {'int': 3955} |
| `desktopPssKb` | {'int': 3955} |
| `hostPssKb` | {'int': 3955} |
| `kind` | {'str': 3955} |
| `memAvailableKb` | {'int': 3955} |
| `memTotalKb` | {'int': 3955} |
| `otherPssKb` | {'int': 3955} |
| `processes` | {'int': 3955} |
| `pssFallbackProcesses` | {'int': 3955} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3955} |
| `boundedLogPssKb` | {'int': 3955} |
| `boxNodeOtherPssKb` | {'int': 3955} |
| `cookiePersistPssKb` | {'int': 3955} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3955} |
| `execDaemonWindowProcesses` | {'int': 3955} |
| `execDaemonWindowPssKb` | {'int': 3955} |
| `kind` | {'str': 3955} |
| `playwrightServerPssKb` | {'int': 3955} |
| `playwrightWorkerPssKb` | {'int': 3955} |
| `sandHostPssKb` | {'int': 3955} |
| `sessionSyncPssKb` | {'int': 3955} |
| `supervisorPssKb` | {'int': 3955} |
| `uaGovernorPssKb` | {'int': 3955} |
| `unrecognizedNodeProcesses` | {'int': 3955} |
| `unrecognizedNodePssKb` | {'int': 3955} |
| `webBotAuthPssKb` | {'int': 3955} |
| `windowRouterPssKb` | {'int': 3955} |
| `xfcePanelPssKb` | {'int': 3955} |
| `xvfbPssKb` | {'int': 3955} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 914} |
| `kind` | {'str': 914} |
| `source` | {'str': 914} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3955 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
