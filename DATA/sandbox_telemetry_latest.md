# sandbox_telemetry_parse — 2026-12-15 17:44:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2810661 lines=6167
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2741 |
| `process_role_sample` | 2741 |
| `store_fuse_start` | 675 |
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
| `chromeBrowserPssKb` | {'int': 2741} |
| `chromeGpuPssKb` | {'int': 2741} |
| `chromeOtherPssKb` | {'int': 2741} |
| `chromeProcesses` | {'int': 2741} |
| `chromeProfiles` | {'int': 2741} |
| `chromeRendererMaxPssKb` | {'int': 2741} |
| `chromeRendererPssKb` | {'int': 2741} |
| `chromeRenderers` | {'int': 2741} |
| `chromeTabs` | {'int': 2741} |
| `chromeTabsProbedProfiles` | {'int': 2741} |
| `chromeUtilityPssKb` | {'int': 2741} |
| `desktopPssKb` | {'int': 2741} |
| `hostPssKb` | {'int': 2741} |
| `kind` | {'str': 2741} |
| `memAvailableKb` | {'int': 2741} |
| `memTotalKb` | {'int': 2741} |
| `otherPssKb` | {'int': 2741} |
| `processes` | {'int': 2741} |
| `pssFallbackProcesses` | {'int': 2741} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2741} |
| `boundedLogPssKb` | {'int': 2741} |
| `boxNodeOtherPssKb` | {'int': 2741} |
| `cookiePersistPssKb` | {'int': 2741} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2741} |
| `execDaemonWindowProcesses` | {'int': 2741} |
| `execDaemonWindowPssKb` | {'int': 2741} |
| `kind` | {'str': 2741} |
| `playwrightServerPssKb` | {'int': 2741} |
| `playwrightWorkerPssKb` | {'int': 2741} |
| `sandHostPssKb` | {'int': 2741} |
| `sessionSyncPssKb` | {'int': 2741} |
| `supervisorPssKb` | {'int': 2741} |
| `uaGovernorPssKb` | {'int': 2741} |
| `unrecognizedNodeProcesses` | {'int': 2741} |
| `unrecognizedNodePssKb` | {'int': 2741} |
| `webBotAuthPssKb` | {'int': 2741} |
| `windowRouterPssKb` | {'int': 2741} |
| `xfcePanelPssKb` | {'int': 2741} |
| `xvfbPssKb` | {'int': 2741} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 675} |
| `kind` | {'str': 675} |
| `source` | {'str': 675} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2741 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
