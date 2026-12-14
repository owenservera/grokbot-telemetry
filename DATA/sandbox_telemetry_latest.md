# sandbox_telemetry_parse — 2026-12-14 18:21:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1813637 lines=4000
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1771 |
| `process_role_sample` | 1771 |
| `store_fuse_start` | 450 |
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
| `chromeBrowserPssKb` | {'int': 1771} |
| `chromeGpuPssKb` | {'int': 1771} |
| `chromeOtherPssKb` | {'int': 1771} |
| `chromeProcesses` | {'int': 1771} |
| `chromeProfiles` | {'int': 1771} |
| `chromeRendererMaxPssKb` | {'int': 1771} |
| `chromeRendererPssKb` | {'int': 1771} |
| `chromeRenderers` | {'int': 1771} |
| `chromeTabs` | {'int': 1771} |
| `chromeTabsProbedProfiles` | {'int': 1771} |
| `chromeUtilityPssKb` | {'int': 1771} |
| `desktopPssKb` | {'int': 1771} |
| `hostPssKb` | {'int': 1771} |
| `kind` | {'str': 1771} |
| `memAvailableKb` | {'int': 1771} |
| `memTotalKb` | {'int': 1771} |
| `otherPssKb` | {'int': 1771} |
| `processes` | {'int': 1771} |
| `pssFallbackProcesses` | {'int': 1771} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1771} |
| `boundedLogPssKb` | {'int': 1771} |
| `boxNodeOtherPssKb` | {'int': 1771} |
| `cookiePersistPssKb` | {'int': 1771} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1771} |
| `execDaemonWindowProcesses` | {'int': 1771} |
| `execDaemonWindowPssKb` | {'int': 1771} |
| `kind` | {'str': 1771} |
| `playwrightServerPssKb` | {'int': 1771} |
| `playwrightWorkerPssKb` | {'int': 1771} |
| `sandHostPssKb` | {'int': 1771} |
| `sessionSyncPssKb` | {'int': 1771} |
| `supervisorPssKb` | {'int': 1771} |
| `uaGovernorPssKb` | {'int': 1771} |
| `unrecognizedNodeProcesses` | {'int': 1771} |
| `unrecognizedNodePssKb` | {'int': 1771} |
| `webBotAuthPssKb` | {'int': 1771} |
| `windowRouterPssKb` | {'int': 1771} |
| `xfcePanelPssKb` | {'int': 1771} |
| `xvfbPssKb` | {'int': 1771} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 450} |
| `kind` | {'str': 450} |
| `source` | {'str': 450} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1771 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
