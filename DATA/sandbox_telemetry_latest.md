# sandbox_telemetry_parse — 2026-12-14 19:09:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1846645 lines=4073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1803 |
| `process_role_sample` | 1803 |
| `store_fuse_start` | 459 |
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
| `chromeBrowserPssKb` | {'int': 1803} |
| `chromeGpuPssKb` | {'int': 1803} |
| `chromeOtherPssKb` | {'int': 1803} |
| `chromeProcesses` | {'int': 1803} |
| `chromeProfiles` | {'int': 1803} |
| `chromeRendererMaxPssKb` | {'int': 1803} |
| `chromeRendererPssKb` | {'int': 1803} |
| `chromeRenderers` | {'int': 1803} |
| `chromeTabs` | {'int': 1803} |
| `chromeTabsProbedProfiles` | {'int': 1803} |
| `chromeUtilityPssKb` | {'int': 1803} |
| `desktopPssKb` | {'int': 1803} |
| `hostPssKb` | {'int': 1803} |
| `kind` | {'str': 1803} |
| `memAvailableKb` | {'int': 1803} |
| `memTotalKb` | {'int': 1803} |
| `otherPssKb` | {'int': 1803} |
| `processes` | {'int': 1803} |
| `pssFallbackProcesses` | {'int': 1803} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1803} |
| `boundedLogPssKb` | {'int': 1803} |
| `boxNodeOtherPssKb` | {'int': 1803} |
| `cookiePersistPssKb` | {'int': 1803} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1803} |
| `execDaemonWindowProcesses` | {'int': 1803} |
| `execDaemonWindowPssKb` | {'int': 1803} |
| `kind` | {'str': 1803} |
| `playwrightServerPssKb` | {'int': 1803} |
| `playwrightWorkerPssKb` | {'int': 1803} |
| `sandHostPssKb` | {'int': 1803} |
| `sessionSyncPssKb` | {'int': 1803} |
| `supervisorPssKb` | {'int': 1803} |
| `uaGovernorPssKb` | {'int': 1803} |
| `unrecognizedNodeProcesses` | {'int': 1803} |
| `unrecognizedNodePssKb` | {'int': 1803} |
| `webBotAuthPssKb` | {'int': 1803} |
| `windowRouterPssKb` | {'int': 1803} |
| `xfcePanelPssKb` | {'int': 1803} |
| `xvfbPssKb` | {'int': 1803} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 459} |
| `kind` | {'str': 459} |
| `source` | {'str': 459} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1803 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
