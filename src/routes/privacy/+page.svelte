<script lang="ts">
    import {title} from "#lib/titleStore";
    import TextPageLayout from '#lib/components/textpage-layout.svelte';
    import sections from '#lib/privacy-policy.json';
    import {Card} from "#lib/components/ui/card";
    import {CardContent, CardHeader, CardTitle} from "#lib/components/ui/card/index.ts";

    title.set("Datenschützerklärung");
</script>

<TextPageLayout title="Datenschützerklärung" subtitle="Angaben gem. Art. 13 DSGVO">

    {#each sections as section, sectionIndex}
        <Card>
            <CardHeader>
                <CardTitle>
                    {sectionIndex + 1}. {section.title}
                </CardTitle>
            </CardHeader>

            <CardContent>
                {section.content}
            </CardContent>
        </Card>
    {/each}
</TextPageLayout>
