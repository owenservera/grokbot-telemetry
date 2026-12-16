# sandbox_telemetry_parse — 2026-12-16 05:01:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3303736 lines=7229
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3221 |
| `process_role_sample` | 3221 |
| `store_fuse_start` | 777 |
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
| `chromeBrowserPssKb` | {'int': 3221} |
| `chromeGpuPssKb` | {'int': 3221} |
| `chromeOtherPssKb` | {'int': 3221} |
| `chromeProcesses` | {'int': 3221} |
| `chromeProfiles` | {'int': 3221} |
| `chromeRendererMaxPssKb` | {'int': 3221} |
| `chromeRendererPssKb` | {'int': 3221} |
| `chromeRenderers` | {'int': 3221} |
| `chromeTabs` | {'int': 3221} |
| `chromeTabsProbedProfiles` | {'int': 3221} |
| `chromeUtilityPssKb` | {'int': 3221} |
| `desktopPssKb` | {'int': 3221} |
| `hostPssKb` | {'int': 3221} |
| `kind` | {'str': 3221} |
| `memAvailableKb` | {'int': 3221} |
| `memTotalKb` | {'int': 3221} |
| `otherPssKb` | {'int': 3221} |
| `processes` | {'int': 3221} |
| `pssFallbackProcesses` | {'int': 3221} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3221} |
| `boundedLogPssKb` | {'int': 3221} |
| `boxNodeOtherPssKb` | {'int': 3221} |
| `cookiePersistPssKb` | {'int': 3221} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3221} |
| `execDaemonWindowProcesses` | {'int': 3221} |
| `execDaemonWindowPssKb` | {'int': 3221} |
| `kind` | {'str': 3221} |
| `playwrightServerPssKb` | {'int': 3221} |
| `playwrightWorkerPssKb` | {'int': 3221} |
| `sandHostPssKb` | {'int': 3221} |
| `sessionSyncPssKb` | {'int': 3221} |
| `supervisorPssKb` | {'int': 3221} |
| `uaGovernorPssKb` | {'int': 3221} |
| `unrecognizedNodeProcesses` | {'int': 3221} |
| `unrecognizedNodePssKb` | {'int': 3221} |
| `webBotAuthPssKb` | {'int': 3221} |
| `windowRouterPssKb` | {'int': 3221} |
| `xfcePanelPssKb` | {'int': 3221} |
| `xvfbPssKb` | {'int': 3221} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 777} |
| `kind` | {'str': 777} |
| `source` | {'str': 777} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3221 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
