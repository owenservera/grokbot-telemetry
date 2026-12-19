# sandbox_telemetry_parse — 2026-12-19 05:05:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6486868 lines=14076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6328 |
| `process_role_sample` | 6328 |
| `store_fuse_start` | 1410 |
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
| `chromeBrowserPssKb` | {'int': 6328} |
| `chromeGpuPssKb` | {'int': 6328} |
| `chromeOtherPssKb` | {'int': 6328} |
| `chromeProcesses` | {'int': 6328} |
| `chromeProfiles` | {'int': 6328} |
| `chromeRendererMaxPssKb` | {'int': 6328} |
| `chromeRendererPssKb` | {'int': 6328} |
| `chromeRenderers` | {'int': 6328} |
| `chromeTabs` | {'int': 6328} |
| `chromeTabsProbedProfiles` | {'int': 6328} |
| `chromeUtilityPssKb` | {'int': 6328} |
| `desktopPssKb` | {'int': 6328} |
| `hostPssKb` | {'int': 6328} |
| `kind` | {'str': 6328} |
| `memAvailableKb` | {'int': 6328} |
| `memTotalKb` | {'int': 6328} |
| `otherPssKb` | {'int': 6328} |
| `processes` | {'int': 6328} |
| `pssFallbackProcesses` | {'int': 6328} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6328} |
| `boundedLogPssKb` | {'int': 6328} |
| `boxNodeOtherPssKb` | {'int': 6328} |
| `cookiePersistPssKb` | {'int': 6328} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6328} |
| `execDaemonWindowProcesses` | {'int': 6328} |
| `execDaemonWindowPssKb` | {'int': 6328} |
| `kind` | {'str': 6328} |
| `playwrightServerPssKb` | {'int': 6328} |
| `playwrightWorkerPssKb` | {'int': 6328} |
| `sandHostPssKb` | {'int': 6328} |
| `sessionSyncPssKb` | {'int': 6328} |
| `supervisorPssKb` | {'int': 6328} |
| `uaGovernorPssKb` | {'int': 6328} |
| `unrecognizedNodeProcesses` | {'int': 6328} |
| `unrecognizedNodePssKb` | {'int': 6328} |
| `webBotAuthPssKb` | {'int': 6328} |
| `windowRouterPssKb` | {'int': 6328} |
| `xfcePanelPssKb` | {'int': 6328} |
| `xvfbPssKb` | {'int': 6328} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1410} |
| `kind` | {'str': 1410} |
| `source` | {'str': 1410} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6328 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
