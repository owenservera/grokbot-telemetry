# sandbox_telemetry_parse — 2026-12-19 02:49:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6396723 lines=13878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6240 |
| `process_role_sample` | 6240 |
| `store_fuse_start` | 1388 |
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
| `chromeBrowserPssKb` | {'int': 6240} |
| `chromeGpuPssKb` | {'int': 6240} |
| `chromeOtherPssKb` | {'int': 6240} |
| `chromeProcesses` | {'int': 6240} |
| `chromeProfiles` | {'int': 6240} |
| `chromeRendererMaxPssKb` | {'int': 6240} |
| `chromeRendererPssKb` | {'int': 6240} |
| `chromeRenderers` | {'int': 6240} |
| `chromeTabs` | {'int': 6240} |
| `chromeTabsProbedProfiles` | {'int': 6240} |
| `chromeUtilityPssKb` | {'int': 6240} |
| `desktopPssKb` | {'int': 6240} |
| `hostPssKb` | {'int': 6240} |
| `kind` | {'str': 6240} |
| `memAvailableKb` | {'int': 6240} |
| `memTotalKb` | {'int': 6240} |
| `otherPssKb` | {'int': 6240} |
| `processes` | {'int': 6240} |
| `pssFallbackProcesses` | {'int': 6240} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6240} |
| `boundedLogPssKb` | {'int': 6240} |
| `boxNodeOtherPssKb` | {'int': 6240} |
| `cookiePersistPssKb` | {'int': 6240} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6240} |
| `execDaemonWindowProcesses` | {'int': 6240} |
| `execDaemonWindowPssKb` | {'int': 6240} |
| `kind` | {'str': 6240} |
| `playwrightServerPssKb` | {'int': 6240} |
| `playwrightWorkerPssKb` | {'int': 6240} |
| `sandHostPssKb` | {'int': 6240} |
| `sessionSyncPssKb` | {'int': 6240} |
| `supervisorPssKb` | {'int': 6240} |
| `uaGovernorPssKb` | {'int': 6240} |
| `unrecognizedNodeProcesses` | {'int': 6240} |
| `unrecognizedNodePssKb` | {'int': 6240} |
| `webBotAuthPssKb` | {'int': 6240} |
| `windowRouterPssKb` | {'int': 6240} |
| `xfcePanelPssKb` | {'int': 6240} |
| `xvfbPssKb` | {'int': 6240} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1388} |
| `kind` | {'str': 1388} |
| `source` | {'str': 1388} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6240 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
