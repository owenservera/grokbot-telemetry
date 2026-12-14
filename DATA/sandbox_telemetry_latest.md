# sandbox_telemetry_parse — 2026-12-15 00:56:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2090745 lines=4598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2041 |
| `process_role_sample` | 2041 |
| `store_fuse_start` | 508 |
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
| `chromeBrowserPssKb` | {'int': 2041} |
| `chromeGpuPssKb` | {'int': 2041} |
| `chromeOtherPssKb` | {'int': 2041} |
| `chromeProcesses` | {'int': 2041} |
| `chromeProfiles` | {'int': 2041} |
| `chromeRendererMaxPssKb` | {'int': 2041} |
| `chromeRendererPssKb` | {'int': 2041} |
| `chromeRenderers` | {'int': 2041} |
| `chromeTabs` | {'int': 2041} |
| `chromeTabsProbedProfiles` | {'int': 2041} |
| `chromeUtilityPssKb` | {'int': 2041} |
| `desktopPssKb` | {'int': 2041} |
| `hostPssKb` | {'int': 2041} |
| `kind` | {'str': 2041} |
| `memAvailableKb` | {'int': 2041} |
| `memTotalKb` | {'int': 2041} |
| `otherPssKb` | {'int': 2041} |
| `processes` | {'int': 2041} |
| `pssFallbackProcesses` | {'int': 2041} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2041} |
| `boundedLogPssKb` | {'int': 2041} |
| `boxNodeOtherPssKb` | {'int': 2041} |
| `cookiePersistPssKb` | {'int': 2041} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2041} |
| `execDaemonWindowProcesses` | {'int': 2041} |
| `execDaemonWindowPssKb` | {'int': 2041} |
| `kind` | {'str': 2041} |
| `playwrightServerPssKb` | {'int': 2041} |
| `playwrightWorkerPssKb` | {'int': 2041} |
| `sandHostPssKb` | {'int': 2041} |
| `sessionSyncPssKb` | {'int': 2041} |
| `supervisorPssKb` | {'int': 2041} |
| `uaGovernorPssKb` | {'int': 2041} |
| `unrecognizedNodeProcesses` | {'int': 2041} |
| `unrecognizedNodePssKb` | {'int': 2041} |
| `webBotAuthPssKb` | {'int': 2041} |
| `windowRouterPssKb` | {'int': 2041} |
| `xfcePanelPssKb` | {'int': 2041} |
| `xvfbPssKb` | {'int': 2041} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 508} |
| `kind` | {'str': 508} |
| `source` | {'str': 508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2041 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
