# sandbox_telemetry_parse — 2026-12-22 04:46:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7243086 lines=15708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7068 |
| `process_role_sample` | 7068 |
| `store_fuse_start` | 1560 |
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
| `chromeBrowserPssKb` | {'int': 7068} |
| `chromeGpuPssKb` | {'int': 7068} |
| `chromeOtherPssKb` | {'int': 7068} |
| `chromeProcesses` | {'int': 7068} |
| `chromeProfiles` | {'int': 7068} |
| `chromeRendererMaxPssKb` | {'int': 7068} |
| `chromeRendererPssKb` | {'int': 7068} |
| `chromeRenderers` | {'int': 7068} |
| `chromeTabs` | {'int': 7068} |
| `chromeTabsProbedProfiles` | {'int': 7068} |
| `chromeUtilityPssKb` | {'int': 7068} |
| `desktopPssKb` | {'int': 7068} |
| `hostPssKb` | {'int': 7068} |
| `kind` | {'str': 7068} |
| `memAvailableKb` | {'int': 7068} |
| `memTotalKb` | {'int': 7068} |
| `otherPssKb` | {'int': 7068} |
| `processes` | {'int': 7068} |
| `pssFallbackProcesses` | {'int': 7068} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7068} |
| `boundedLogPssKb` | {'int': 7068} |
| `boxNodeOtherPssKb` | {'int': 7068} |
| `cookiePersistPssKb` | {'int': 7068} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7068} |
| `execDaemonWindowProcesses` | {'int': 7068} |
| `execDaemonWindowPssKb` | {'int': 7068} |
| `kind` | {'str': 7068} |
| `playwrightServerPssKb` | {'int': 7068} |
| `playwrightWorkerPssKb` | {'int': 7068} |
| `sandHostPssKb` | {'int': 7068} |
| `sessionSyncPssKb` | {'int': 7068} |
| `supervisorPssKb` | {'int': 7068} |
| `uaGovernorPssKb` | {'int': 7068} |
| `unrecognizedNodeProcesses` | {'int': 7068} |
| `unrecognizedNodePssKb` | {'int': 7068} |
| `webBotAuthPssKb` | {'int': 7068} |
| `windowRouterPssKb` | {'int': 7068} |
| `xfcePanelPssKb` | {'int': 7068} |
| `xvfbPssKb` | {'int': 7068} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1560} |
| `kind` | {'str': 1560} |
| `source` | {'str': 1560} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7068 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
