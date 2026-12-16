# sandbox_telemetry_parse — 2026-12-16 05:17:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3312047 lines=7248
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3229 |
| `process_role_sample` | 3229 |
| `store_fuse_start` | 780 |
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
| `chromeBrowserPssKb` | {'int': 3229} |
| `chromeGpuPssKb` | {'int': 3229} |
| `chromeOtherPssKb` | {'int': 3229} |
| `chromeProcesses` | {'int': 3229} |
| `chromeProfiles` | {'int': 3229} |
| `chromeRendererMaxPssKb` | {'int': 3229} |
| `chromeRendererPssKb` | {'int': 3229} |
| `chromeRenderers` | {'int': 3229} |
| `chromeTabs` | {'int': 3229} |
| `chromeTabsProbedProfiles` | {'int': 3229} |
| `chromeUtilityPssKb` | {'int': 3229} |
| `desktopPssKb` | {'int': 3229} |
| `hostPssKb` | {'int': 3229} |
| `kind` | {'str': 3229} |
| `memAvailableKb` | {'int': 3229} |
| `memTotalKb` | {'int': 3229} |
| `otherPssKb` | {'int': 3229} |
| `processes` | {'int': 3229} |
| `pssFallbackProcesses` | {'int': 3229} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3229} |
| `boundedLogPssKb` | {'int': 3229} |
| `boxNodeOtherPssKb` | {'int': 3229} |
| `cookiePersistPssKb` | {'int': 3229} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3229} |
| `execDaemonWindowProcesses` | {'int': 3229} |
| `execDaemonWindowPssKb` | {'int': 3229} |
| `kind` | {'str': 3229} |
| `playwrightServerPssKb` | {'int': 3229} |
| `playwrightWorkerPssKb` | {'int': 3229} |
| `sandHostPssKb` | {'int': 3229} |
| `sessionSyncPssKb` | {'int': 3229} |
| `supervisorPssKb` | {'int': 3229} |
| `uaGovernorPssKb` | {'int': 3229} |
| `unrecognizedNodeProcesses` | {'int': 3229} |
| `unrecognizedNodePssKb` | {'int': 3229} |
| `webBotAuthPssKb` | {'int': 3229} |
| `windowRouterPssKb` | {'int': 3229} |
| `xfcePanelPssKb` | {'int': 3229} |
| `xvfbPssKb` | {'int': 3229} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 780} |
| `kind` | {'str': 780} |
| `source` | {'str': 780} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3229 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
