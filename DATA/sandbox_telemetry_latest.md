# sandbox_telemetry_parse — 2026-12-15 16:21:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2750950 lines=6037
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2683 |
| `process_role_sample` | 2683 |
| `store_fuse_start` | 661 |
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
| `chromeBrowserPssKb` | {'int': 2683} |
| `chromeGpuPssKb` | {'int': 2683} |
| `chromeOtherPssKb` | {'int': 2683} |
| `chromeProcesses` | {'int': 2683} |
| `chromeProfiles` | {'int': 2683} |
| `chromeRendererMaxPssKb` | {'int': 2683} |
| `chromeRendererPssKb` | {'int': 2683} |
| `chromeRenderers` | {'int': 2683} |
| `chromeTabs` | {'int': 2683} |
| `chromeTabsProbedProfiles` | {'int': 2683} |
| `chromeUtilityPssKb` | {'int': 2683} |
| `desktopPssKb` | {'int': 2683} |
| `hostPssKb` | {'int': 2683} |
| `kind` | {'str': 2683} |
| `memAvailableKb` | {'int': 2683} |
| `memTotalKb` | {'int': 2683} |
| `otherPssKb` | {'int': 2683} |
| `processes` | {'int': 2683} |
| `pssFallbackProcesses` | {'int': 2683} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2683} |
| `boundedLogPssKb` | {'int': 2683} |
| `boxNodeOtherPssKb` | {'int': 2683} |
| `cookiePersistPssKb` | {'int': 2683} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2683} |
| `execDaemonWindowProcesses` | {'int': 2683} |
| `execDaemonWindowPssKb` | {'int': 2683} |
| `kind` | {'str': 2683} |
| `playwrightServerPssKb` | {'int': 2683} |
| `playwrightWorkerPssKb` | {'int': 2683} |
| `sandHostPssKb` | {'int': 2683} |
| `sessionSyncPssKb` | {'int': 2683} |
| `supervisorPssKb` | {'int': 2683} |
| `uaGovernorPssKb` | {'int': 2683} |
| `unrecognizedNodeProcesses` | {'int': 2683} |
| `unrecognizedNodePssKb` | {'int': 2683} |
| `webBotAuthPssKb` | {'int': 2683} |
| `windowRouterPssKb` | {'int': 2683} |
| `xfcePanelPssKb` | {'int': 2683} |
| `xvfbPssKb` | {'int': 2683} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 661} |
| `kind` | {'str': 661} |
| `source` | {'str': 661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2683 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
