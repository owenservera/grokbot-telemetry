# sandbox_telemetry_parse — 2026-12-18 03:54:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5421575 lines=11764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5286 |
| `process_role_sample` | 5286 |
| `store_fuse_start` | 1182 |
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
| `chromeBrowserPssKb` | {'int': 5286} |
| `chromeGpuPssKb` | {'int': 5286} |
| `chromeOtherPssKb` | {'int': 5286} |
| `chromeProcesses` | {'int': 5286} |
| `chromeProfiles` | {'int': 5286} |
| `chromeRendererMaxPssKb` | {'int': 5286} |
| `chromeRendererPssKb` | {'int': 5286} |
| `chromeRenderers` | {'int': 5286} |
| `chromeTabs` | {'int': 5286} |
| `chromeTabsProbedProfiles` | {'int': 5286} |
| `chromeUtilityPssKb` | {'int': 5286} |
| `desktopPssKb` | {'int': 5286} |
| `hostPssKb` | {'int': 5286} |
| `kind` | {'str': 5286} |
| `memAvailableKb` | {'int': 5286} |
| `memTotalKb` | {'int': 5286} |
| `otherPssKb` | {'int': 5286} |
| `processes` | {'int': 5286} |
| `pssFallbackProcesses` | {'int': 5286} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5286} |
| `boundedLogPssKb` | {'int': 5286} |
| `boxNodeOtherPssKb` | {'int': 5286} |
| `cookiePersistPssKb` | {'int': 5286} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5286} |
| `execDaemonWindowProcesses` | {'int': 5286} |
| `execDaemonWindowPssKb` | {'int': 5286} |
| `kind` | {'str': 5286} |
| `playwrightServerPssKb` | {'int': 5286} |
| `playwrightWorkerPssKb` | {'int': 5286} |
| `sandHostPssKb` | {'int': 5286} |
| `sessionSyncPssKb` | {'int': 5286} |
| `supervisorPssKb` | {'int': 5286} |
| `uaGovernorPssKb` | {'int': 5286} |
| `unrecognizedNodeProcesses` | {'int': 5286} |
| `unrecognizedNodePssKb` | {'int': 5286} |
| `webBotAuthPssKb` | {'int': 5286} |
| `windowRouterPssKb` | {'int': 5286} |
| `xfcePanelPssKb` | {'int': 5286} |
| `xvfbPssKb` | {'int': 5286} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1182} |
| `kind` | {'str': 1182} |
| `source` | {'str': 1182} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5286 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
