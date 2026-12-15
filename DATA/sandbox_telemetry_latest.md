# sandbox_telemetry_parse — 2026-12-15 07:31:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2377269 lines=5218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2320 |
| `process_role_sample` | 2320 |
| `store_fuse_start` | 570 |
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
| `chromeBrowserPssKb` | {'int': 2320} |
| `chromeGpuPssKb` | {'int': 2320} |
| `chromeOtherPssKb` | {'int': 2320} |
| `chromeProcesses` | {'int': 2320} |
| `chromeProfiles` | {'int': 2320} |
| `chromeRendererMaxPssKb` | {'int': 2320} |
| `chromeRendererPssKb` | {'int': 2320} |
| `chromeRenderers` | {'int': 2320} |
| `chromeTabs` | {'int': 2320} |
| `chromeTabsProbedProfiles` | {'int': 2320} |
| `chromeUtilityPssKb` | {'int': 2320} |
| `desktopPssKb` | {'int': 2320} |
| `hostPssKb` | {'int': 2320} |
| `kind` | {'str': 2320} |
| `memAvailableKb` | {'int': 2320} |
| `memTotalKb` | {'int': 2320} |
| `otherPssKb` | {'int': 2320} |
| `processes` | {'int': 2320} |
| `pssFallbackProcesses` | {'int': 2320} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2320} |
| `boundedLogPssKb` | {'int': 2320} |
| `boxNodeOtherPssKb` | {'int': 2320} |
| `cookiePersistPssKb` | {'int': 2320} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2320} |
| `execDaemonWindowProcesses` | {'int': 2320} |
| `execDaemonWindowPssKb` | {'int': 2320} |
| `kind` | {'str': 2320} |
| `playwrightServerPssKb` | {'int': 2320} |
| `playwrightWorkerPssKb` | {'int': 2320} |
| `sandHostPssKb` | {'int': 2320} |
| `sessionSyncPssKb` | {'int': 2320} |
| `supervisorPssKb` | {'int': 2320} |
| `uaGovernorPssKb` | {'int': 2320} |
| `unrecognizedNodeProcesses` | {'int': 2320} |
| `unrecognizedNodePssKb` | {'int': 2320} |
| `webBotAuthPssKb` | {'int': 2320} |
| `windowRouterPssKb` | {'int': 2320} |
| `xfcePanelPssKb` | {'int': 2320} |
| `xvfbPssKb` | {'int': 2320} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 570} |
| `kind` | {'str': 570} |
| `source` | {'str': 570} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2320 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
