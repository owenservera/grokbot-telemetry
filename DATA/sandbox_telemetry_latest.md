# sandbox_telemetry_parse — 2026-12-15 04:37:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2250815 lines=4943
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2197 |
| `process_role_sample` | 2197 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2197} |
| `chromeGpuPssKb` | {'int': 2197} |
| `chromeOtherPssKb` | {'int': 2197} |
| `chromeProcesses` | {'int': 2197} |
| `chromeProfiles` | {'int': 2197} |
| `chromeRendererMaxPssKb` | {'int': 2197} |
| `chromeRendererPssKb` | {'int': 2197} |
| `chromeRenderers` | {'int': 2197} |
| `chromeTabs` | {'int': 2197} |
| `chromeTabsProbedProfiles` | {'int': 2197} |
| `chromeUtilityPssKb` | {'int': 2197} |
| `desktopPssKb` | {'int': 2197} |
| `hostPssKb` | {'int': 2197} |
| `kind` | {'str': 2197} |
| `memAvailableKb` | {'int': 2197} |
| `memTotalKb` | {'int': 2197} |
| `otherPssKb` | {'int': 2197} |
| `processes` | {'int': 2197} |
| `pssFallbackProcesses` | {'int': 2197} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2197} |
| `boundedLogPssKb` | {'int': 2197} |
| `boxNodeOtherPssKb` | {'int': 2197} |
| `cookiePersistPssKb` | {'int': 2197} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2197} |
| `execDaemonWindowProcesses` | {'int': 2197} |
| `execDaemonWindowPssKb` | {'int': 2197} |
| `kind` | {'str': 2197} |
| `playwrightServerPssKb` | {'int': 2197} |
| `playwrightWorkerPssKb` | {'int': 2197} |
| `sandHostPssKb` | {'int': 2197} |
| `sessionSyncPssKb` | {'int': 2197} |
| `supervisorPssKb` | {'int': 2197} |
| `uaGovernorPssKb` | {'int': 2197} |
| `unrecognizedNodeProcesses` | {'int': 2197} |
| `unrecognizedNodePssKb` | {'int': 2197} |
| `webBotAuthPssKb` | {'int': 2197} |
| `windowRouterPssKb` | {'int': 2197} |
| `xfcePanelPssKb` | {'int': 2197} |
| `xvfbPssKb` | {'int': 2197} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2197 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
