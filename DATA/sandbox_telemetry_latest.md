# sandbox_telemetry_parse — 2026-12-15 19:58:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2909245 lines=6379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2837 |
| `process_role_sample` | 2837 |
| `store_fuse_start` | 695 |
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
| `chromeBrowserPssKb` | {'int': 2837} |
| `chromeGpuPssKb` | {'int': 2837} |
| `chromeOtherPssKb` | {'int': 2837} |
| `chromeProcesses` | {'int': 2837} |
| `chromeProfiles` | {'int': 2837} |
| `chromeRendererMaxPssKb` | {'int': 2837} |
| `chromeRendererPssKb` | {'int': 2837} |
| `chromeRenderers` | {'int': 2837} |
| `chromeTabs` | {'int': 2837} |
| `chromeTabsProbedProfiles` | {'int': 2837} |
| `chromeUtilityPssKb` | {'int': 2837} |
| `desktopPssKb` | {'int': 2837} |
| `hostPssKb` | {'int': 2837} |
| `kind` | {'str': 2837} |
| `memAvailableKb` | {'int': 2837} |
| `memTotalKb` | {'int': 2837} |
| `otherPssKb` | {'int': 2837} |
| `processes` | {'int': 2837} |
| `pssFallbackProcesses` | {'int': 2837} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2837} |
| `boundedLogPssKb` | {'int': 2837} |
| `boxNodeOtherPssKb` | {'int': 2837} |
| `cookiePersistPssKb` | {'int': 2837} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2837} |
| `execDaemonWindowProcesses` | {'int': 2837} |
| `execDaemonWindowPssKb` | {'int': 2837} |
| `kind` | {'str': 2837} |
| `playwrightServerPssKb` | {'int': 2837} |
| `playwrightWorkerPssKb` | {'int': 2837} |
| `sandHostPssKb` | {'int': 2837} |
| `sessionSyncPssKb` | {'int': 2837} |
| `supervisorPssKb` | {'int': 2837} |
| `uaGovernorPssKb` | {'int': 2837} |
| `unrecognizedNodeProcesses` | {'int': 2837} |
| `unrecognizedNodePssKb` | {'int': 2837} |
| `webBotAuthPssKb` | {'int': 2837} |
| `windowRouterPssKb` | {'int': 2837} |
| `xfcePanelPssKb` | {'int': 2837} |
| `xvfbPssKb` | {'int': 2837} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 695} |
| `kind` | {'str': 695} |
| `source` | {'str': 695} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2837 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
