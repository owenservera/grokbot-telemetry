# sandbox_telemetry_parse — 2026-12-16 13:54:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3683630 lines=8045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3591 |
| `process_role_sample` | 3591 |
| `store_fuse_start` | 853 |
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
| `chromeBrowserPssKb` | {'int': 3591} |
| `chromeGpuPssKb` | {'int': 3591} |
| `chromeOtherPssKb` | {'int': 3591} |
| `chromeProcesses` | {'int': 3591} |
| `chromeProfiles` | {'int': 3591} |
| `chromeRendererMaxPssKb` | {'int': 3591} |
| `chromeRendererPssKb` | {'int': 3591} |
| `chromeRenderers` | {'int': 3591} |
| `chromeTabs` | {'int': 3591} |
| `chromeTabsProbedProfiles` | {'int': 3591} |
| `chromeUtilityPssKb` | {'int': 3591} |
| `desktopPssKb` | {'int': 3591} |
| `hostPssKb` | {'int': 3591} |
| `kind` | {'str': 3591} |
| `memAvailableKb` | {'int': 3591} |
| `memTotalKb` | {'int': 3591} |
| `otherPssKb` | {'int': 3591} |
| `processes` | {'int': 3591} |
| `pssFallbackProcesses` | {'int': 3591} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3591} |
| `boundedLogPssKb` | {'int': 3591} |
| `boxNodeOtherPssKb` | {'int': 3591} |
| `cookiePersistPssKb` | {'int': 3591} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3591} |
| `execDaemonWindowProcesses` | {'int': 3591} |
| `execDaemonWindowPssKb` | {'int': 3591} |
| `kind` | {'str': 3591} |
| `playwrightServerPssKb` | {'int': 3591} |
| `playwrightWorkerPssKb` | {'int': 3591} |
| `sandHostPssKb` | {'int': 3591} |
| `sessionSyncPssKb` | {'int': 3591} |
| `supervisorPssKb` | {'int': 3591} |
| `uaGovernorPssKb` | {'int': 3591} |
| `unrecognizedNodeProcesses` | {'int': 3591} |
| `unrecognizedNodePssKb` | {'int': 3591} |
| `webBotAuthPssKb` | {'int': 3591} |
| `windowRouterPssKb` | {'int': 3591} |
| `xfcePanelPssKb` | {'int': 3591} |
| `xvfbPssKb` | {'int': 3591} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 853} |
| `kind` | {'str': 853} |
| `source` | {'str': 853} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3591 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
