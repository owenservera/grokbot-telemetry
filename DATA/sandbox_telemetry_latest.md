# sandbox_telemetry_parse — 2026-12-16 08:50:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3472309 lines=7593
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3385 |
| `process_role_sample` | 3385 |
| `store_fuse_start` | 813 |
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
| `chromeBrowserPssKb` | {'int': 3385} |
| `chromeGpuPssKb` | {'int': 3385} |
| `chromeOtherPssKb` | {'int': 3385} |
| `chromeProcesses` | {'int': 3385} |
| `chromeProfiles` | {'int': 3385} |
| `chromeRendererMaxPssKb` | {'int': 3385} |
| `chromeRendererPssKb` | {'int': 3385} |
| `chromeRenderers` | {'int': 3385} |
| `chromeTabs` | {'int': 3385} |
| `chromeTabsProbedProfiles` | {'int': 3385} |
| `chromeUtilityPssKb` | {'int': 3385} |
| `desktopPssKb` | {'int': 3385} |
| `hostPssKb` | {'int': 3385} |
| `kind` | {'str': 3385} |
| `memAvailableKb` | {'int': 3385} |
| `memTotalKb` | {'int': 3385} |
| `otherPssKb` | {'int': 3385} |
| `processes` | {'int': 3385} |
| `pssFallbackProcesses` | {'int': 3385} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3385} |
| `boundedLogPssKb` | {'int': 3385} |
| `boxNodeOtherPssKb` | {'int': 3385} |
| `cookiePersistPssKb` | {'int': 3385} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3385} |
| `execDaemonWindowProcesses` | {'int': 3385} |
| `execDaemonWindowPssKb` | {'int': 3385} |
| `kind` | {'str': 3385} |
| `playwrightServerPssKb` | {'int': 3385} |
| `playwrightWorkerPssKb` | {'int': 3385} |
| `sandHostPssKb` | {'int': 3385} |
| `sessionSyncPssKb` | {'int': 3385} |
| `supervisorPssKb` | {'int': 3385} |
| `uaGovernorPssKb` | {'int': 3385} |
| `unrecognizedNodeProcesses` | {'int': 3385} |
| `unrecognizedNodePssKb` | {'int': 3385} |
| `webBotAuthPssKb` | {'int': 3385} |
| `windowRouterPssKb` | {'int': 3385} |
| `xfcePanelPssKb` | {'int': 3385} |
| `xvfbPssKb` | {'int': 3385} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 813} |
| `kind` | {'str': 813} |
| `source` | {'str': 813} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3385 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
