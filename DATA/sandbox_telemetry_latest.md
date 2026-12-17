# sandbox_telemetry_parse — 2026-12-17 21:58:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5165683 lines=11215
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5036 |
| `process_role_sample` | 5036 |
| `store_fuse_start` | 1133 |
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
| `chromeBrowserPssKb` | {'int': 5036} |
| `chromeGpuPssKb` | {'int': 5036} |
| `chromeOtherPssKb` | {'int': 5036} |
| `chromeProcesses` | {'int': 5036} |
| `chromeProfiles` | {'int': 5036} |
| `chromeRendererMaxPssKb` | {'int': 5036} |
| `chromeRendererPssKb` | {'int': 5036} |
| `chromeRenderers` | {'int': 5036} |
| `chromeTabs` | {'int': 5036} |
| `chromeTabsProbedProfiles` | {'int': 5036} |
| `chromeUtilityPssKb` | {'int': 5036} |
| `desktopPssKb` | {'int': 5036} |
| `hostPssKb` | {'int': 5036} |
| `kind` | {'str': 5036} |
| `memAvailableKb` | {'int': 5036} |
| `memTotalKb` | {'int': 5036} |
| `otherPssKb` | {'int': 5036} |
| `processes` | {'int': 5036} |
| `pssFallbackProcesses` | {'int': 5036} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5036} |
| `boundedLogPssKb` | {'int': 5036} |
| `boxNodeOtherPssKb` | {'int': 5036} |
| `cookiePersistPssKb` | {'int': 5036} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5036} |
| `execDaemonWindowProcesses` | {'int': 5036} |
| `execDaemonWindowPssKb` | {'int': 5036} |
| `kind` | {'str': 5036} |
| `playwrightServerPssKb` | {'int': 5036} |
| `playwrightWorkerPssKb` | {'int': 5036} |
| `sandHostPssKb` | {'int': 5036} |
| `sessionSyncPssKb` | {'int': 5036} |
| `supervisorPssKb` | {'int': 5036} |
| `uaGovernorPssKb` | {'int': 5036} |
| `unrecognizedNodeProcesses` | {'int': 5036} |
| `unrecognizedNodePssKb` | {'int': 5036} |
| `webBotAuthPssKb` | {'int': 5036} |
| `windowRouterPssKb` | {'int': 5036} |
| `xfcePanelPssKb` | {'int': 5036} |
| `xvfbPssKb` | {'int': 5036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1133} |
| `kind` | {'str': 1133} |
| `source` | {'str': 1133} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5036 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
