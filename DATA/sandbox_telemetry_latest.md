# sandbox_telemetry_parse — 2026-12-18 08:30:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5628668 lines=12209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5489 |
| `process_role_sample` | 5489 |
| `store_fuse_start` | 1221 |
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
| `chromeBrowserPssKb` | {'int': 5489} |
| `chromeGpuPssKb` | {'int': 5489} |
| `chromeOtherPssKb` | {'int': 5489} |
| `chromeProcesses` | {'int': 5489} |
| `chromeProfiles` | {'int': 5489} |
| `chromeRendererMaxPssKb` | {'int': 5489} |
| `chromeRendererPssKb` | {'int': 5489} |
| `chromeRenderers` | {'int': 5489} |
| `chromeTabs` | {'int': 5489} |
| `chromeTabsProbedProfiles` | {'int': 5489} |
| `chromeUtilityPssKb` | {'int': 5489} |
| `desktopPssKb` | {'int': 5489} |
| `hostPssKb` | {'int': 5489} |
| `kind` | {'str': 5489} |
| `memAvailableKb` | {'int': 5489} |
| `memTotalKb` | {'int': 5489} |
| `otherPssKb` | {'int': 5489} |
| `processes` | {'int': 5489} |
| `pssFallbackProcesses` | {'int': 5489} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5489} |
| `boundedLogPssKb` | {'int': 5489} |
| `boxNodeOtherPssKb` | {'int': 5489} |
| `cookiePersistPssKb` | {'int': 5489} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5489} |
| `execDaemonWindowProcesses` | {'int': 5489} |
| `execDaemonWindowPssKb` | {'int': 5489} |
| `kind` | {'str': 5489} |
| `playwrightServerPssKb` | {'int': 5489} |
| `playwrightWorkerPssKb` | {'int': 5489} |
| `sandHostPssKb` | {'int': 5489} |
| `sessionSyncPssKb` | {'int': 5489} |
| `supervisorPssKb` | {'int': 5489} |
| `uaGovernorPssKb` | {'int': 5489} |
| `unrecognizedNodeProcesses` | {'int': 5489} |
| `unrecognizedNodePssKb` | {'int': 5489} |
| `webBotAuthPssKb` | {'int': 5489} |
| `windowRouterPssKb` | {'int': 5489} |
| `xfcePanelPssKb` | {'int': 5489} |
| `xvfbPssKb` | {'int': 5489} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1221} |
| `kind` | {'str': 1221} |
| `source` | {'str': 1221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5489 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
