# sandbox_telemetry_parse — 2026-12-18 00:48:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5285717 lines=11472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5153 |
| `process_role_sample` | 5153 |
| `store_fuse_start` | 1156 |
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
| `chromeBrowserPssKb` | {'int': 5153} |
| `chromeGpuPssKb` | {'int': 5153} |
| `chromeOtherPssKb` | {'int': 5153} |
| `chromeProcesses` | {'int': 5153} |
| `chromeProfiles` | {'int': 5153} |
| `chromeRendererMaxPssKb` | {'int': 5153} |
| `chromeRendererPssKb` | {'int': 5153} |
| `chromeRenderers` | {'int': 5153} |
| `chromeTabs` | {'int': 5153} |
| `chromeTabsProbedProfiles` | {'int': 5153} |
| `chromeUtilityPssKb` | {'int': 5153} |
| `desktopPssKb` | {'int': 5153} |
| `hostPssKb` | {'int': 5153} |
| `kind` | {'str': 5153} |
| `memAvailableKb` | {'int': 5153} |
| `memTotalKb` | {'int': 5153} |
| `otherPssKb` | {'int': 5153} |
| `processes` | {'int': 5153} |
| `pssFallbackProcesses` | {'int': 5153} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5153} |
| `boundedLogPssKb` | {'int': 5153} |
| `boxNodeOtherPssKb` | {'int': 5153} |
| `cookiePersistPssKb` | {'int': 5153} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5153} |
| `execDaemonWindowProcesses` | {'int': 5153} |
| `execDaemonWindowPssKb` | {'int': 5153} |
| `kind` | {'str': 5153} |
| `playwrightServerPssKb` | {'int': 5153} |
| `playwrightWorkerPssKb` | {'int': 5153} |
| `sandHostPssKb` | {'int': 5153} |
| `sessionSyncPssKb` | {'int': 5153} |
| `supervisorPssKb` | {'int': 5153} |
| `uaGovernorPssKb` | {'int': 5153} |
| `unrecognizedNodeProcesses` | {'int': 5153} |
| `unrecognizedNodePssKb` | {'int': 5153} |
| `webBotAuthPssKb` | {'int': 5153} |
| `windowRouterPssKb` | {'int': 5153} |
| `xfcePanelPssKb` | {'int': 5153} |
| `xvfbPssKb` | {'int': 5153} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1156} |
| `kind` | {'str': 1156} |
| `source` | {'str': 1156} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5153 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
