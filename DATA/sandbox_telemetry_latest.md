# sandbox_telemetry_parse — 2026-12-23 07:19:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8345410 lines=18091
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8141 |
| `process_role_sample` | 8141 |
| `store_fuse_start` | 1797 |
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
| `chromeBrowserPssKb` | {'int': 8141} |
| `chromeGpuPssKb` | {'int': 8141} |
| `chromeOtherPssKb` | {'int': 8141} |
| `chromeProcesses` | {'int': 8141} |
| `chromeProfiles` | {'int': 8141} |
| `chromeRendererMaxPssKb` | {'int': 8141} |
| `chromeRendererPssKb` | {'int': 8141} |
| `chromeRenderers` | {'int': 8141} |
| `chromeTabs` | {'int': 8141} |
| `chromeTabsProbedProfiles` | {'int': 8141} |
| `chromeUtilityPssKb` | {'int': 8141} |
| `desktopPssKb` | {'int': 8141} |
| `hostPssKb` | {'int': 8141} |
| `kind` | {'str': 8141} |
| `memAvailableKb` | {'int': 8141} |
| `memTotalKb` | {'int': 8141} |
| `otherPssKb` | {'int': 8141} |
| `processes` | {'int': 8141} |
| `pssFallbackProcesses` | {'int': 8141} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8141} |
| `boundedLogPssKb` | {'int': 8141} |
| `boxNodeOtherPssKb` | {'int': 8141} |
| `cookiePersistPssKb` | {'int': 8141} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8141} |
| `execDaemonWindowProcesses` | {'int': 8141} |
| `execDaemonWindowPssKb` | {'int': 8141} |
| `kind` | {'str': 8141} |
| `playwrightServerPssKb` | {'int': 8141} |
| `playwrightWorkerPssKb` | {'int': 8141} |
| `sandHostPssKb` | {'int': 8141} |
| `sessionSyncPssKb` | {'int': 8141} |
| `supervisorPssKb` | {'int': 8141} |
| `uaGovernorPssKb` | {'int': 8141} |
| `unrecognizedNodeProcesses` | {'int': 8141} |
| `unrecognizedNodePssKb` | {'int': 8141} |
| `webBotAuthPssKb` | {'int': 8141} |
| `windowRouterPssKb` | {'int': 8141} |
| `xfcePanelPssKb` | {'int': 8141} |
| `xvfbPssKb` | {'int': 8141} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1797} |
| `kind` | {'str': 1797} |
| `source` | {'str': 1797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8141 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
