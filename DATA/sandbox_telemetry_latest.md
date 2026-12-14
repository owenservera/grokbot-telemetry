# sandbox_telemetry_parse — 2026-12-14 22:01:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1962823 lines=4326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1916 |
| `process_role_sample` | 1916 |
| `store_fuse_start` | 486 |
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
| `chromeBrowserPssKb` | {'int': 1916} |
| `chromeGpuPssKb` | {'int': 1916} |
| `chromeOtherPssKb` | {'int': 1916} |
| `chromeProcesses` | {'int': 1916} |
| `chromeProfiles` | {'int': 1916} |
| `chromeRendererMaxPssKb` | {'int': 1916} |
| `chromeRendererPssKb` | {'int': 1916} |
| `chromeRenderers` | {'int': 1916} |
| `chromeTabs` | {'int': 1916} |
| `chromeTabsProbedProfiles` | {'int': 1916} |
| `chromeUtilityPssKb` | {'int': 1916} |
| `desktopPssKb` | {'int': 1916} |
| `hostPssKb` | {'int': 1916} |
| `kind` | {'str': 1916} |
| `memAvailableKb` | {'int': 1916} |
| `memTotalKb` | {'int': 1916} |
| `otherPssKb` | {'int': 1916} |
| `processes` | {'int': 1916} |
| `pssFallbackProcesses` | {'int': 1916} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1916} |
| `boundedLogPssKb` | {'int': 1916} |
| `boxNodeOtherPssKb` | {'int': 1916} |
| `cookiePersistPssKb` | {'int': 1916} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1916} |
| `execDaemonWindowProcesses` | {'int': 1916} |
| `execDaemonWindowPssKb` | {'int': 1916} |
| `kind` | {'str': 1916} |
| `playwrightServerPssKb` | {'int': 1916} |
| `playwrightWorkerPssKb` | {'int': 1916} |
| `sandHostPssKb` | {'int': 1916} |
| `sessionSyncPssKb` | {'int': 1916} |
| `supervisorPssKb` | {'int': 1916} |
| `uaGovernorPssKb` | {'int': 1916} |
| `unrecognizedNodeProcesses` | {'int': 1916} |
| `unrecognizedNodePssKb` | {'int': 1916} |
| `webBotAuthPssKb` | {'int': 1916} |
| `windowRouterPssKb` | {'int': 1916} |
| `xfcePanelPssKb` | {'int': 1916} |
| `xvfbPssKb` | {'int': 1916} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 486} |
| `kind` | {'str': 486} |
| `source` | {'str': 486} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1916 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
