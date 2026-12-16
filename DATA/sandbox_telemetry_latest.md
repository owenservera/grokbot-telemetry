# sandbox_telemetry_parse — 2026-12-16 20:14:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3978406 lines=8668
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3879 |
| `process_role_sample` | 3879 |
| `store_fuse_start` | 900 |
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
| `chromeBrowserPssKb` | {'int': 3879} |
| `chromeGpuPssKb` | {'int': 3879} |
| `chromeOtherPssKb` | {'int': 3879} |
| `chromeProcesses` | {'int': 3879} |
| `chromeProfiles` | {'int': 3879} |
| `chromeRendererMaxPssKb` | {'int': 3879} |
| `chromeRendererPssKb` | {'int': 3879} |
| `chromeRenderers` | {'int': 3879} |
| `chromeTabs` | {'int': 3879} |
| `chromeTabsProbedProfiles` | {'int': 3879} |
| `chromeUtilityPssKb` | {'int': 3879} |
| `desktopPssKb` | {'int': 3879} |
| `hostPssKb` | {'int': 3879} |
| `kind` | {'str': 3879} |
| `memAvailableKb` | {'int': 3879} |
| `memTotalKb` | {'int': 3879} |
| `otherPssKb` | {'int': 3879} |
| `processes` | {'int': 3879} |
| `pssFallbackProcesses` | {'int': 3879} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3879} |
| `boundedLogPssKb` | {'int': 3879} |
| `boxNodeOtherPssKb` | {'int': 3879} |
| `cookiePersistPssKb` | {'int': 3879} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3879} |
| `execDaemonWindowProcesses` | {'int': 3879} |
| `execDaemonWindowPssKb` | {'int': 3879} |
| `kind` | {'str': 3879} |
| `playwrightServerPssKb` | {'int': 3879} |
| `playwrightWorkerPssKb` | {'int': 3879} |
| `sandHostPssKb` | {'int': 3879} |
| `sessionSyncPssKb` | {'int': 3879} |
| `supervisorPssKb` | {'int': 3879} |
| `uaGovernorPssKb` | {'int': 3879} |
| `unrecognizedNodeProcesses` | {'int': 3879} |
| `unrecognizedNodePssKb` | {'int': 3879} |
| `webBotAuthPssKb` | {'int': 3879} |
| `windowRouterPssKb` | {'int': 3879} |
| `xfcePanelPssKb` | {'int': 3879} |
| `xvfbPssKb` | {'int': 3879} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 900} |
| `kind` | {'str': 900} |
| `source` | {'str': 900} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3879 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
