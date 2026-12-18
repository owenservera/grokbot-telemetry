# sandbox_telemetry_parse — 2026-12-18 16:40:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5963205 lines=12937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5816 |
| `process_role_sample` | 5816 |
| `store_fuse_start` | 1295 |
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
| `chromeBrowserPssKb` | {'int': 5816} |
| `chromeGpuPssKb` | {'int': 5816} |
| `chromeOtherPssKb` | {'int': 5816} |
| `chromeProcesses` | {'int': 5816} |
| `chromeProfiles` | {'int': 5816} |
| `chromeRendererMaxPssKb` | {'int': 5816} |
| `chromeRendererPssKb` | {'int': 5816} |
| `chromeRenderers` | {'int': 5816} |
| `chromeTabs` | {'int': 5816} |
| `chromeTabsProbedProfiles` | {'int': 5816} |
| `chromeUtilityPssKb` | {'int': 5816} |
| `desktopPssKb` | {'int': 5816} |
| `hostPssKb` | {'int': 5816} |
| `kind` | {'str': 5816} |
| `memAvailableKb` | {'int': 5816} |
| `memTotalKb` | {'int': 5816} |
| `otherPssKb` | {'int': 5816} |
| `processes` | {'int': 5816} |
| `pssFallbackProcesses` | {'int': 5816} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5816} |
| `boundedLogPssKb` | {'int': 5816} |
| `boxNodeOtherPssKb` | {'int': 5816} |
| `cookiePersistPssKb` | {'int': 5816} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5816} |
| `execDaemonWindowProcesses` | {'int': 5816} |
| `execDaemonWindowPssKb` | {'int': 5816} |
| `kind` | {'str': 5816} |
| `playwrightServerPssKb` | {'int': 5816} |
| `playwrightWorkerPssKb` | {'int': 5816} |
| `sandHostPssKb` | {'int': 5816} |
| `sessionSyncPssKb` | {'int': 5816} |
| `supervisorPssKb` | {'int': 5816} |
| `uaGovernorPssKb` | {'int': 5816} |
| `unrecognizedNodeProcesses` | {'int': 5816} |
| `unrecognizedNodePssKb` | {'int': 5816} |
| `webBotAuthPssKb` | {'int': 5816} |
| `windowRouterPssKb` | {'int': 5816} |
| `xfcePanelPssKb` | {'int': 5816} |
| `xvfbPssKb` | {'int': 5816} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1295} |
| `kind` | {'str': 1295} |
| `source` | {'str': 1295} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5816 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
