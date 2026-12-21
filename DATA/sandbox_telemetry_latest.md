# sandbox_telemetry_parse — 2026-12-21 17:24:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6759768 lines=14661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6595 |
| `process_role_sample` | 6595 |
| `store_fuse_start` | 1459 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6595} |
| `chromeGpuPssKb` | {'int': 6595} |
| `chromeOtherPssKb` | {'int': 6595} |
| `chromeProcesses` | {'int': 6595} |
| `chromeProfiles` | {'int': 6595} |
| `chromeRendererMaxPssKb` | {'int': 6595} |
| `chromeRendererPssKb` | {'int': 6595} |
| `chromeRenderers` | {'int': 6595} |
| `chromeTabs` | {'int': 6595} |
| `chromeTabsProbedProfiles` | {'int': 6595} |
| `chromeUtilityPssKb` | {'int': 6595} |
| `desktopPssKb` | {'int': 6595} |
| `hostPssKb` | {'int': 6595} |
| `kind` | {'str': 6595} |
| `memAvailableKb` | {'int': 6595} |
| `memTotalKb` | {'int': 6595} |
| `otherPssKb` | {'int': 6595} |
| `processes` | {'int': 6595} |
| `pssFallbackProcesses` | {'int': 6595} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6595} |
| `boundedLogPssKb` | {'int': 6595} |
| `boxNodeOtherPssKb` | {'int': 6595} |
| `cookiePersistPssKb` | {'int': 6595} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6595} |
| `execDaemonWindowProcesses` | {'int': 6595} |
| `execDaemonWindowPssKb` | {'int': 6595} |
| `kind` | {'str': 6595} |
| `playwrightServerPssKb` | {'int': 6595} |
| `playwrightWorkerPssKb` | {'int': 6595} |
| `sandHostPssKb` | {'int': 6595} |
| `sessionSyncPssKb` | {'int': 6595} |
| `supervisorPssKb` | {'int': 6595} |
| `uaGovernorPssKb` | {'int': 6595} |
| `unrecognizedNodeProcesses` | {'int': 6595} |
| `unrecognizedNodePssKb` | {'int': 6595} |
| `webBotAuthPssKb` | {'int': 6595} |
| `windowRouterPssKb` | {'int': 6595} |
| `xfcePanelPssKb` | {'int': 6595} |
| `xvfbPssKb` | {'int': 6595} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1459} |
| `kind` | {'str': 1459} |
| `source` | {'str': 1459} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6595 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
