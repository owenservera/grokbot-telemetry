# sandbox_telemetry_parse — 2026-12-16 22:29:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4085080 lines=8896
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3983 |
| `process_role_sample` | 3983 |
| `store_fuse_start` | 920 |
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
| `chromeBrowserPssKb` | {'int': 3983} |
| `chromeGpuPssKb` | {'int': 3983} |
| `chromeOtherPssKb` | {'int': 3983} |
| `chromeProcesses` | {'int': 3983} |
| `chromeProfiles` | {'int': 3983} |
| `chromeRendererMaxPssKb` | {'int': 3983} |
| `chromeRendererPssKb` | {'int': 3983} |
| `chromeRenderers` | {'int': 3983} |
| `chromeTabs` | {'int': 3983} |
| `chromeTabsProbedProfiles` | {'int': 3983} |
| `chromeUtilityPssKb` | {'int': 3983} |
| `desktopPssKb` | {'int': 3983} |
| `hostPssKb` | {'int': 3983} |
| `kind` | {'str': 3983} |
| `memAvailableKb` | {'int': 3983} |
| `memTotalKb` | {'int': 3983} |
| `otherPssKb` | {'int': 3983} |
| `processes` | {'int': 3983} |
| `pssFallbackProcesses` | {'int': 3983} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3983} |
| `boundedLogPssKb` | {'int': 3983} |
| `boxNodeOtherPssKb` | {'int': 3983} |
| `cookiePersistPssKb` | {'int': 3983} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3983} |
| `execDaemonWindowProcesses` | {'int': 3983} |
| `execDaemonWindowPssKb` | {'int': 3983} |
| `kind` | {'str': 3983} |
| `playwrightServerPssKb` | {'int': 3983} |
| `playwrightWorkerPssKb` | {'int': 3983} |
| `sandHostPssKb` | {'int': 3983} |
| `sessionSyncPssKb` | {'int': 3983} |
| `supervisorPssKb` | {'int': 3983} |
| `uaGovernorPssKb` | {'int': 3983} |
| `unrecognizedNodeProcesses` | {'int': 3983} |
| `unrecognizedNodePssKb` | {'int': 3983} |
| `webBotAuthPssKb` | {'int': 3983} |
| `windowRouterPssKb` | {'int': 3983} |
| `xfcePanelPssKb` | {'int': 3983} |
| `xvfbPssKb` | {'int': 3983} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 920} |
| `kind` | {'str': 920} |
| `source` | {'str': 920} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3983 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
