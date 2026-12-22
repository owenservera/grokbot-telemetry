# sandbox_telemetry_parse — 2026-12-22 05:53:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7295910 lines=15819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7120 |
| `process_role_sample` | 7120 |
| `store_fuse_start` | 1567 |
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
| `chromeBrowserPssKb` | {'int': 7120} |
| `chromeGpuPssKb` | {'int': 7120} |
| `chromeOtherPssKb` | {'int': 7120} |
| `chromeProcesses` | {'int': 7120} |
| `chromeProfiles` | {'int': 7120} |
| `chromeRendererMaxPssKb` | {'int': 7120} |
| `chromeRendererPssKb` | {'int': 7120} |
| `chromeRenderers` | {'int': 7120} |
| `chromeTabs` | {'int': 7120} |
| `chromeTabsProbedProfiles` | {'int': 7120} |
| `chromeUtilityPssKb` | {'int': 7120} |
| `desktopPssKb` | {'int': 7120} |
| `hostPssKb` | {'int': 7120} |
| `kind` | {'str': 7120} |
| `memAvailableKb` | {'int': 7120} |
| `memTotalKb` | {'int': 7120} |
| `otherPssKb` | {'int': 7120} |
| `processes` | {'int': 7120} |
| `pssFallbackProcesses` | {'int': 7120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7120} |
| `boundedLogPssKb` | {'int': 7120} |
| `boxNodeOtherPssKb` | {'int': 7120} |
| `cookiePersistPssKb` | {'int': 7120} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7120} |
| `execDaemonWindowProcesses` | {'int': 7120} |
| `execDaemonWindowPssKb` | {'int': 7120} |
| `kind` | {'str': 7120} |
| `playwrightServerPssKb` | {'int': 7120} |
| `playwrightWorkerPssKb` | {'int': 7120} |
| `sandHostPssKb` | {'int': 7120} |
| `sessionSyncPssKb` | {'int': 7120} |
| `supervisorPssKb` | {'int': 7120} |
| `uaGovernorPssKb` | {'int': 7120} |
| `unrecognizedNodeProcesses` | {'int': 7120} |
| `unrecognizedNodePssKb` | {'int': 7120} |
| `webBotAuthPssKb` | {'int': 7120} |
| `windowRouterPssKb` | {'int': 7120} |
| `xfcePanelPssKb` | {'int': 7120} |
| `xvfbPssKb` | {'int': 7120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1567} |
| `kind` | {'str': 1567} |
| `source` | {'str': 1567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
