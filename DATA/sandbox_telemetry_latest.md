# sandbox_telemetry_parse — 2026-12-18 02:45:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5369530 lines=11652
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5235 |
| `process_role_sample` | 5235 |
| `store_fuse_start` | 1172 |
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
| `chromeBrowserPssKb` | {'int': 5235} |
| `chromeGpuPssKb` | {'int': 5235} |
| `chromeOtherPssKb` | {'int': 5235} |
| `chromeProcesses` | {'int': 5235} |
| `chromeProfiles` | {'int': 5235} |
| `chromeRendererMaxPssKb` | {'int': 5235} |
| `chromeRendererPssKb` | {'int': 5235} |
| `chromeRenderers` | {'int': 5235} |
| `chromeTabs` | {'int': 5235} |
| `chromeTabsProbedProfiles` | {'int': 5235} |
| `chromeUtilityPssKb` | {'int': 5235} |
| `desktopPssKb` | {'int': 5235} |
| `hostPssKb` | {'int': 5235} |
| `kind` | {'str': 5235} |
| `memAvailableKb` | {'int': 5235} |
| `memTotalKb` | {'int': 5235} |
| `otherPssKb` | {'int': 5235} |
| `processes` | {'int': 5235} |
| `pssFallbackProcesses` | {'int': 5235} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5235} |
| `boundedLogPssKb` | {'int': 5235} |
| `boxNodeOtherPssKb` | {'int': 5235} |
| `cookiePersistPssKb` | {'int': 5235} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5235} |
| `execDaemonWindowProcesses` | {'int': 5235} |
| `execDaemonWindowPssKb` | {'int': 5235} |
| `kind` | {'str': 5235} |
| `playwrightServerPssKb` | {'int': 5235} |
| `playwrightWorkerPssKb` | {'int': 5235} |
| `sandHostPssKb` | {'int': 5235} |
| `sessionSyncPssKb` | {'int': 5235} |
| `supervisorPssKb` | {'int': 5235} |
| `uaGovernorPssKb` | {'int': 5235} |
| `unrecognizedNodeProcesses` | {'int': 5235} |
| `unrecognizedNodePssKb` | {'int': 5235} |
| `webBotAuthPssKb` | {'int': 5235} |
| `windowRouterPssKb` | {'int': 5235} |
| `xfcePanelPssKb` | {'int': 5235} |
| `xvfbPssKb` | {'int': 5235} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1172} |
| `kind` | {'str': 1172} |
| `source` | {'str': 1172} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5235 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
