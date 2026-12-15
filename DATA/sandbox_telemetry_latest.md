# sandbox_telemetry_parse — 2026-12-15 14:38:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2679897 lines=5881
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2614 |
| `process_role_sample` | 2614 |
| `store_fuse_start` | 645 |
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
| `chromeBrowserPssKb` | {'int': 2614} |
| `chromeGpuPssKb` | {'int': 2614} |
| `chromeOtherPssKb` | {'int': 2614} |
| `chromeProcesses` | {'int': 2614} |
| `chromeProfiles` | {'int': 2614} |
| `chromeRendererMaxPssKb` | {'int': 2614} |
| `chromeRendererPssKb` | {'int': 2614} |
| `chromeRenderers` | {'int': 2614} |
| `chromeTabs` | {'int': 2614} |
| `chromeTabsProbedProfiles` | {'int': 2614} |
| `chromeUtilityPssKb` | {'int': 2614} |
| `desktopPssKb` | {'int': 2614} |
| `hostPssKb` | {'int': 2614} |
| `kind` | {'str': 2614} |
| `memAvailableKb` | {'int': 2614} |
| `memTotalKb` | {'int': 2614} |
| `otherPssKb` | {'int': 2614} |
| `processes` | {'int': 2614} |
| `pssFallbackProcesses` | {'int': 2614} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2614} |
| `boundedLogPssKb` | {'int': 2614} |
| `boxNodeOtherPssKb` | {'int': 2614} |
| `cookiePersistPssKb` | {'int': 2614} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2614} |
| `execDaemonWindowProcesses` | {'int': 2614} |
| `execDaemonWindowPssKb` | {'int': 2614} |
| `kind` | {'str': 2614} |
| `playwrightServerPssKb` | {'int': 2614} |
| `playwrightWorkerPssKb` | {'int': 2614} |
| `sandHostPssKb` | {'int': 2614} |
| `sessionSyncPssKb` | {'int': 2614} |
| `supervisorPssKb` | {'int': 2614} |
| `uaGovernorPssKb` | {'int': 2614} |
| `unrecognizedNodeProcesses` | {'int': 2614} |
| `unrecognizedNodePssKb` | {'int': 2614} |
| `webBotAuthPssKb` | {'int': 2614} |
| `windowRouterPssKb` | {'int': 2614} |
| `xfcePanelPssKb` | {'int': 2614} |
| `xvfbPssKb` | {'int': 2614} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 645} |
| `kind` | {'str': 645} |
| `source` | {'str': 645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2614 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
