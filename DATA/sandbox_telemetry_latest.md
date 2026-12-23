# sandbox_telemetry_parse — 2026-12-23 01:56:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8097185 lines=17572
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7898 |
| `process_role_sample` | 7898 |
| `store_fuse_start` | 1764 |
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
| `chromeBrowserPssKb` | {'int': 7898} |
| `chromeGpuPssKb` | {'int': 7898} |
| `chromeOtherPssKb` | {'int': 7898} |
| `chromeProcesses` | {'int': 7898} |
| `chromeProfiles` | {'int': 7898} |
| `chromeRendererMaxPssKb` | {'int': 7898} |
| `chromeRendererPssKb` | {'int': 7898} |
| `chromeRenderers` | {'int': 7898} |
| `chromeTabs` | {'int': 7898} |
| `chromeTabsProbedProfiles` | {'int': 7898} |
| `chromeUtilityPssKb` | {'int': 7898} |
| `desktopPssKb` | {'int': 7898} |
| `hostPssKb` | {'int': 7898} |
| `kind` | {'str': 7898} |
| `memAvailableKb` | {'int': 7898} |
| `memTotalKb` | {'int': 7898} |
| `otherPssKb` | {'int': 7898} |
| `processes` | {'int': 7898} |
| `pssFallbackProcesses` | {'int': 7898} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7898} |
| `boundedLogPssKb` | {'int': 7898} |
| `boxNodeOtherPssKb` | {'int': 7898} |
| `cookiePersistPssKb` | {'int': 7898} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7898} |
| `execDaemonWindowProcesses` | {'int': 7898} |
| `execDaemonWindowPssKb` | {'int': 7898} |
| `kind` | {'str': 7898} |
| `playwrightServerPssKb` | {'int': 7898} |
| `playwrightWorkerPssKb` | {'int': 7898} |
| `sandHostPssKb` | {'int': 7898} |
| `sessionSyncPssKb` | {'int': 7898} |
| `supervisorPssKb` | {'int': 7898} |
| `uaGovernorPssKb` | {'int': 7898} |
| `unrecognizedNodeProcesses` | {'int': 7898} |
| `unrecognizedNodePssKb` | {'int': 7898} |
| `webBotAuthPssKb` | {'int': 7898} |
| `windowRouterPssKb` | {'int': 7898} |
| `xfcePanelPssKb` | {'int': 7898} |
| `xvfbPssKb` | {'int': 7898} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1764} |
| `kind` | {'str': 1764} |
| `source` | {'str': 1764} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7898 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
