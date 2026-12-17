# sandbox_telemetry_parse — 2026-12-17 18:19:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5004203 lines=10863
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4879 |
| `process_role_sample` | 4879 |
| `store_fuse_start` | 1095 |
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
| `chromeBrowserPssKb` | {'int': 4879} |
| `chromeGpuPssKb` | {'int': 4879} |
| `chromeOtherPssKb` | {'int': 4879} |
| `chromeProcesses` | {'int': 4879} |
| `chromeProfiles` | {'int': 4879} |
| `chromeRendererMaxPssKb` | {'int': 4879} |
| `chromeRendererPssKb` | {'int': 4879} |
| `chromeRenderers` | {'int': 4879} |
| `chromeTabs` | {'int': 4879} |
| `chromeTabsProbedProfiles` | {'int': 4879} |
| `chromeUtilityPssKb` | {'int': 4879} |
| `desktopPssKb` | {'int': 4879} |
| `hostPssKb` | {'int': 4879} |
| `kind` | {'str': 4879} |
| `memAvailableKb` | {'int': 4879} |
| `memTotalKb` | {'int': 4879} |
| `otherPssKb` | {'int': 4879} |
| `processes` | {'int': 4879} |
| `pssFallbackProcesses` | {'int': 4879} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4879} |
| `boundedLogPssKb` | {'int': 4879} |
| `boxNodeOtherPssKb` | {'int': 4879} |
| `cookiePersistPssKb` | {'int': 4879} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4879} |
| `execDaemonWindowProcesses` | {'int': 4879} |
| `execDaemonWindowPssKb` | {'int': 4879} |
| `kind` | {'str': 4879} |
| `playwrightServerPssKb` | {'int': 4879} |
| `playwrightWorkerPssKb` | {'int': 4879} |
| `sandHostPssKb` | {'int': 4879} |
| `sessionSyncPssKb` | {'int': 4879} |
| `supervisorPssKb` | {'int': 4879} |
| `uaGovernorPssKb` | {'int': 4879} |
| `unrecognizedNodeProcesses` | {'int': 4879} |
| `unrecognizedNodePssKb` | {'int': 4879} |
| `webBotAuthPssKb` | {'int': 4879} |
| `windowRouterPssKb` | {'int': 4879} |
| `xfcePanelPssKb` | {'int': 4879} |
| `xvfbPssKb` | {'int': 4879} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1095} |
| `kind` | {'str': 1095} |
| `source` | {'str': 1095} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4879 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
