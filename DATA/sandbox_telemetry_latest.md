# sandbox_telemetry_parse — 2026-12-17 11:11:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4674693 lines=10155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4558 |
| `process_role_sample` | 4558 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4558} |
| `chromeGpuPssKb` | {'int': 4558} |
| `chromeOtherPssKb` | {'int': 4558} |
| `chromeProcesses` | {'int': 4558} |
| `chromeProfiles` | {'int': 4558} |
| `chromeRendererMaxPssKb` | {'int': 4558} |
| `chromeRendererPssKb` | {'int': 4558} |
| `chromeRenderers` | {'int': 4558} |
| `chromeTabs` | {'int': 4558} |
| `chromeTabsProbedProfiles` | {'int': 4558} |
| `chromeUtilityPssKb` | {'int': 4558} |
| `desktopPssKb` | {'int': 4558} |
| `hostPssKb` | {'int': 4558} |
| `kind` | {'str': 4558} |
| `memAvailableKb` | {'int': 4558} |
| `memTotalKb` | {'int': 4558} |
| `otherPssKb` | {'int': 4558} |
| `processes` | {'int': 4558} |
| `pssFallbackProcesses` | {'int': 4558} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4558} |
| `boundedLogPssKb` | {'int': 4558} |
| `boxNodeOtherPssKb` | {'int': 4558} |
| `cookiePersistPssKb` | {'int': 4558} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4558} |
| `execDaemonWindowProcesses` | {'int': 4558} |
| `execDaemonWindowPssKb` | {'int': 4558} |
| `kind` | {'str': 4558} |
| `playwrightServerPssKb` | {'int': 4558} |
| `playwrightWorkerPssKb` | {'int': 4558} |
| `sandHostPssKb` | {'int': 4558} |
| `sessionSyncPssKb` | {'int': 4558} |
| `supervisorPssKb` | {'int': 4558} |
| `uaGovernorPssKb` | {'int': 4558} |
| `unrecognizedNodeProcesses` | {'int': 4558} |
| `unrecognizedNodePssKb` | {'int': 4558} |
| `webBotAuthPssKb` | {'int': 4558} |
| `windowRouterPssKb` | {'int': 4558} |
| `xfcePanelPssKb` | {'int': 4558} |
| `xvfbPssKb` | {'int': 4558} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4558 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
